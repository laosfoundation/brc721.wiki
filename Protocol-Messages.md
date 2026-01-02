# Protocol Messages

This page documents how `brc721` instructions are serialized in Bitcoin transactions. Today the only command is **register collection**, but the envelope was designed to allow more commands without changing the parsing rules.

## OP_RETURN Envelope

- Every protocol transaction dedicates its **first output** to an `OP_RETURN` script that carries the message payload.
- The script layout is fixed:

```
scriptPubKey = OP_RETURN OP_PUSHNUM_15 <PUSHDATA(payload)>
```

  - `OP_PUSHNUM_15` (`0x5f`) is the `BRC721_CODE`. It acts as a namespace marker so scanners can filter `OP_RETURN` outputs cheaply.
  - The payload is a compact byte array whose first byte is always the command id.
- `Brc721Output::new` always sets the output value to 0 sat to avoid burning funds, and the parser rejects scripts that do not match the exact opcode pattern.

## Payload Layout

All payloads follow the same shape:

1. **Command byte** – selects the action to perform.
2. **Command-specific data**.

### Command 0x00 – Register Collection

Used by the `tx register-collection --collection-address 0x<20-bytes>` CLI command. It connects a 20-byte EVM collection address (H160) to the transaction that announces it.

| Byte(s) | Description |
| --- | --- |
| `0` | Command id. `0x00` means `RegisterCollection`. Any other value is rejected. |
| `1‒20` | Raw 20-byte EVM collection address (`RegisterCollectionData::ADDR_LEN`). Bytes are stored exactly as provided in hex (big-endian). |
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
| next | Group count `m`. Each group maps a batch of slots to a specific `TxOut`. Must be `>= 1`. |
| Per group | *Output index* (`u8`, must be `>= 1` as output `0` is the OP_RETURN) followed by the number of slot items (singles and/or ranges) assigned to that output (`u8`, must be `>= 1`). |
| Per slot item | A 1-byte tag, followed by either a single slot or a slot range encoded using `varint96` (unsigned LEB128, minimally encoded). `0x00` = single slot (`slot`), `0x01` = slot range (`start`, `end`). |

`varint96` is an unsigned LEB128 integer capped at `2^96-1` (max 14 bytes). Non-minimal encodings are rejected. Slot ranges are inclusive and must satisfy `start < end` (single-slot ownership must use the `0x00` item tag).

The full layout is therefore:

```
command (1 byte)
collection_height (varint96, u64)
collection_tx_index (varint96, u32)
group_count (1 byte)
repeat group_count times:
    output_index (1 byte)
    item_count (1 byte)
    repeat item_count times:
        item_tag (1 byte)
        if item_tag == 0x00:
            slot (varint96)
        if item_tag == 0x01:
            slot_start (varint96)
            slot_end   (varint96)
```

For every slot listed in the payload, the parser combines the slot number with the `h160` address proven by **Input0** (via its signature) to derive the unique `TokenID = slot || h160`. Each group’s slot set is then linked to `TxOut[output_index]`, and the indexer records the `(collection, TokenID, outpoint)` tuple in the UTXOL set as long as:

1. The referenced collection (`block_height:tx_index`) was previously registered.
2. The transaction contains all referenced outputs (i.e. `output_index < tx.output.len()`).
3. None of the `(collection, slot, h160)` combinations have been registered before.

By expanding slot ranges locally but storing only compact records, the command keeps the OP_RETURN payload small while still supporting bulk registrations.

The CLI can assemble these transactions via:

```
brc721 tx register-ownership \
  --collection-id 840000:2 \
  --assignment bc1px...@600:0-9 \
  --assignment bc1qy...:10-25,30-35
```

Each `--assignment` maps to one transaction output (after the OP_RETURN), optionally overriding the sat amount per output with `@amount`.
