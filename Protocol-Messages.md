This page documents how `brc721` instructions are serialized in Bitcoin transactions. The envelope is designed to allow multiple commands without changing the parsing rules.

## OP_RETURN Envelope

- Every protocol transaction dedicates its **first output** to an `OP_RETURN` script that carries the message payload.
- The script layout is fixed:

```
scriptPubKey = OP_RETURN OP_PUSHNUM_15 <PUSHDATA(payload)>
```

  - `OP_PUSHNUM_15` (`0x5f`) is the `BRC721_CODE`. It acts as a namespace marker so scanners can filter `OP_RETURN` outputs cheaply.
  - The payload is a compact byte array whose first byte is always the command id.
- `Brc721OpReturnOutput::new` always sets the output value to 0 sat to avoid burning funds, and the parser rejects scripts that do not match the exact opcode pattern.

## Payload Layout

All payloads follow the same shape:

1. **Command byte** – selects the action to perform.
2. **Command-specific data**.

### Command 0x00 – Register Collection

Used by the `tx register-collection --evm-collection-address 0x<20-bytes>` CLI command. It connects a 20-byte EVM collection address (H160) to the transaction that announces it.

| Byte(s) | Description |
| --- | --- |
| `0` | Command id. `0x00` means `RegisterCollection`. Any other value is rejected. |
| `1-20` | Raw 20-byte EVM collection address (`RegisterCollectionData::ADDR_LEN`). Bytes are stored exactly as provided in hex (big-endian). |
| `21` | Rebase flag. `0x00` = not rebaseable, `0x01` = rebaseable. Any other value raises `InvalidRebaseFlag`. |

Total payload length = `1 + 20 + 1 = 22` bytes. Scripts that push more or fewer bytes cause an `InvalidLength` error and are ignored by the parser.

#### Example

Register a collection at `0xffff0123ffffffffffffffffffffffff3210ffff` with `rebaseable=false`:

- **Payload hex**:  
  `00ffff0123ffffffffffffffffffffffff3210ffff00`
- **Script hex**:  
  `6a 5f 16 00ffff0123ffffffffffffffffffffffff3210ffff00`  
  (`0x6a` = `OP_RETURN`, `0x5f` = `OP_PUSHNUM_15`, `0x16` = payload length 22 bytes).

When this output appears as the first output in a transaction, `brc721` records the collection under the key `<block_height>:<tx_index>` along with the decoded address and rebase flag.

### Command 0x01 – Register Ownership

The **Register Ownership** command assigns pre-minted tokens to specific Bitcoin outputs. Its payload keeps the on-chain footprint small by grouping consecutive slot numbers and reusing existing transaction outputs.

| Byte(s) | Description |
| --- | --- |
| `0` | Command id. `0x01` means `RegisterOwnership`. |
| `1..` | Collection block height (`varint96`, `u64`, minimally encoded). |
| next | Collection transaction index within that block (`varint96`, `u32`, minimally encoded). |
| next | Group count `m` (`varint96`). Must be `>= 1`. |
| Per group | Slot item count `n` (`varint96`, must be `>= 1`). Output index is implicit: group `0` applies to `TxOut[1]`, group `1` to `TxOut[2]`, etc. |
| Per slot item | A 1-byte tag, followed by either a single slot or a slot range encoded using `varint96` (unsigned LEB128, minimally encoded). `0x00` = single slot (`slot`), `0x01` = slot range (`start`, `end`). |

`varint96` is an unsigned LEB128 integer capped at `2^96-1` (max 14 bytes). Non-minimal encodings are rejected. Slot ranges are inclusive and must satisfy `start < end` (single-slot ownership must use the `0x00` item tag).

The full layout is therefore:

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

- Group `i` applies to `TxOut[i + 1]` (because `vout=0` is the protocol `OP_RETURN`).
- The transaction must have at least `1 + group_count` outputs (OP_RETURN + one spendable output per group).
- To keep the mapping stable, any additional change output(s) should come after the group outputs.

An indexer may treat `TxOut[i + 1]` as the ownership UTXO for every slot in group `i`, as long as the referenced collection (`block_height:tx_index`) was previously registered and no slot is registered more than once for the same collection.

By expanding slot ranges locally but storing only compact records, the command keeps the OP_RETURN payload small while still supporting bulk registrations.

The `tx register-ownership` CLI currently assembles a single-group transaction (so the ownership output is `vout=1`):

```
brc721 tx register-ownership \
  --collection-id 840000:2 \
  --slots "0..=9,42,10..=19"
```

Slots are comma-separated. A range uses `start..=end` (inclusive) and requires `start < end`; a single slot is written as just `N`.
