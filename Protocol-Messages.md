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
