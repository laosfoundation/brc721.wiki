# Protocol Messages

This page documents how brc721 instructions are serialized in Bitcoin transactions.

## OP_RETURN Envelope

- Every protocol transaction dedicates its first output (vout=0) to an OP_RETURN script that carries the message payload.
- The script layout is fixed:

```
scriptPubKey = OP_RETURN OP_PUSHNUM_15 <PUSHDATA(payload)>
```

  - OP_PUSHNUM_15 (0x5f) is the BRC721_CODE marker so scanners can filter OP_RETURN outputs cheaply.
  - The payload is a compact byte array whose first byte is always the command id.
- `Brc721OpReturnOutput::new` always sets the output value to 0 sat, and the parser rejects scripts that do not match the exact opcode pattern.

## Payload Layout

All payloads follow the same shape:

1. Command byte
2. Command-specific data

Command ids:

- 0x00: Register Collection
- 0x01: Register Ownership
- 0x02: Mix Transfer

`varint96` is an unsigned LEB128 integer capped at 2^96-1 (max 14 bytes). Non-minimal encodings are rejected.

### Command 0x00 - Register Collection

Used by the `tx register-collection --evm-collection-address 0x<20-bytes>` CLI command. It connects a 20-byte EVM collection address (H160) to the transaction that announces it.

| Byte(s) | Description |
| --- | --- |
| 0 | Command id. 0x00 means RegisterCollection. Any other value is rejected. |
| 1-20 | Raw 20-byte EVM collection address (RegisterCollectionData::ADDR_LEN). Bytes are stored exactly as provided in hex (big-endian). |
| 21 | Rebase flag. 0x00 = not rebaseable, 0x01 = rebaseable. Any other value raises InvalidRebaseFlag. |

Total payload length = 1 + 20 + 1 = 22 bytes. Scripts that push more or fewer bytes cause an InvalidLength error and are ignored by the parser.

Example:

Register a collection at 0xffff0123ffffffffffffffffffffffff3210ffff with rebaseable=false:

- Payload hex:
  `00ffff0123ffffffffffffffffffffffff3210ffff00`
- Script hex:
  `6a 5f 16 00ffff0123ffffffffffffffffffffffff3210ffff00`

### Command 0x01 - Register Ownership

The Register Ownership command assigns pre-minted tokens to specific Bitcoin outputs. Its payload keeps the on-chain footprint small by grouping consecutive slot numbers and reusing existing transaction outputs.

| Byte(s) | Description |
| --- | --- |
| 0 | Command id. 0x01 means RegisterOwnership. |
| 1.. | Collection block height (varint96, u64, minimally encoded). |
| next | Collection transaction index within that block (varint96, u32, minimally encoded). |
| next | Group count m (varint96). Must be >= 1. |
| Per group | Slot item count n (varint96, must be >= 1). Output index is implicit: group 0 applies to TxOut[1], group 1 to TxOut[2], etc. |
| Per slot item | A 1-byte tag, followed by either a single slot or a slot range encoded using varint96. 0x00 = single slot (slot), 0x01 = slot range (start, end). |

Slot ranges are inclusive and must satisfy start < end. Single-slot ownership must use the 0x00 item tag.

Full layout:

```
command (1 byte)
collection_height (varint96, u64)
collection_tx_index (varint96, u32)
group_count (varint96)
repeat group_count times:
    item_count (varint96)
    repeat item_count times:
        item_tag (1 byte)
        if item_tag == 0x00:
            slot (varint96)
        if item_tag == 0x01:
            slot_start (varint96)
            slot_end   (varint96)
```

Output mapping:

- Group i applies to TxOut[i + 1] (vout=0 is the protocol OP_RETURN).
- The transaction must have at least 1 + group_count outputs (OP_RETURN + one spendable output per group).
- Additional change outputs should come after the group outputs.

The CLI currently assembles a single-group transaction (so the ownership output is vout=1):

```
brc721 tx register-ownership \
  --collection-id 840000:2 \
  --slots "0..=9,42,10..=19"
```

Slots are comma-separated. A range uses start..=end (inclusive) and requires start < end; a single slot is written as just N.

### Command 0x02 - Mix Transfer

Mix transfers explicitly map token indices from ownership inputs to specific outputs. One output must be designated as the complement set to receive any indices not listed elsewhere.

Indexing rules:

- All NFTs across the ownership inputs are treated as one continuous index list.
- Inputs are processed in the order they appear in the transaction.
- Ownership inputs must be the first inputs in the transaction; any additional inputs after them are ignored by the indexer and may fund fees.
- Within a single input, token order follows the indexer's stored range order for that UTXO (inherited from previous registrations or transfers).

Payload layout:

```
command (1 byte)
output_count (varint96)
repeat output_count times:
    range_count (varint96)
    repeat range_count times:
        start (varint96)
        end   (varint96)
```

Rules:

- output_count is the number of mapped outputs (m). The transaction must have at least m + 1 outputs (OP_RETURN + mapped outputs).
- output_count must be at least 1.
- Exactly one output must use range_count = 0. This is the complement output.
- On-chain ranges are half-open: start is inclusive, end is exclusive, so 0 <= start < end.
- The CLI accepts inclusive syntax `..=` and converts it to end-exclusive before encoding. For example, `2..=3` becomes `2..4` on-chain.
- A single index is allowed in the CLI: `3` is shorthand for `3..=3`.
- Ranges across outputs must not overlap.
- At least one explicit range must be provided unless output_count = 1 (single complement output).
- Any indices not covered by explicit ranges (including indices beyond the highest explicit end when token count is larger) are assigned to the complement output.

Example (send indices 2 and 3 to output 1, everything else to output 2):

```
brc721 tx mix \
  --outpoint <TXID:VOUT> \
  --output <DEST_ADDR>:2..=3 \
  --output <CHANGE_ADDR>:complement
```

In this example, indices 0 and 1 (and any remaining indices after 3) go to the complement output.
See [Mix Examples](Mix-Examples.md) for more patterns.
