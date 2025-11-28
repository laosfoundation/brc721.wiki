# Architecture

This page summarizes the moving parts that make `brc721` work: how the daemon consumes Bitcoin Core data, processes protocol messages, persists state, and exposes wallet + HTTP surfaces. All terminology matches the Rust modules under `src/`.

## High-Level View

```
             ┌─────────────────┐
             │ Bitcoin Core    │
             │ (main/test/reg) │
             └────────┬────────┘
                      │ JSON-RPC (blocks, mempool, wallet ops)
                      ▼
┌──────────────┐  stream  ┌──────────────┐   parse & validate   ┌──────────────┐
│ Scanner      │ ───────▶ │ BRC721 Parser│ ───────────────────▶ │ Storage (DB) │
│ (scanner.rs) │          │ (parser/*)   │                     │ sqlite/sqlx  │
└──────┬───────┘          └─────┬────────┘                     └──────┬───────┘
       │                         │                                     │
       │                         │                                     │
       │                         │                                     ▼
       │                         │                            HTTP API / CLI
       │                         │                            (rest.rs / cli/*)
       │                         │                                     │
       └─────────────── wallet tx builder & signer (wallet/*, commands/*) ───┘
```

Core ideas:

- **Single source of truth** is on Bitcoin: the scanner consumes confirmed blocks and hands each first-output `OP_RETURN` to the parser.
- **Stateless parser** enforces the byte-level invariants (command id, data length, flags) before passing data to storage.
- **Storage layer** (SQLite via `storage::*`) persists decoded collections and the last processed block height so the scanner can resume.
- **Wallet and CLI** reuse Bitcoin Core RPC for building/sending transactions and share the same data structures as the parser. REST handlers wrap those functions for remote control.

## Components

- **Scanner (`scanner.rs`, `core.rs`)**  
  - Subscribes to new blocks (polling via RPC) and wraps processing inside a transaction (`Storage::begin_tx`).  
  - Calls `Brc721Parser::parse_block` for each block, then persists the `last_block` marker once the block is digested.
- **Parser (`parser/`)**  
  - `brc721_parser.rs` inspects the first `TxOut` per transaction.  
  - `brc721_output.rs` ensures scripts look like `OP_RETURN OP_PUSHNUM_15 <payload>`.  
  - `brc721_message.rs` decodes the payload into a typed enum. Currently only `RegisterCollection` is supported.  
  - Per-command digest modules (e.g. `parser/register_collection.rs`) run storage mutations.
- **Storage (`storage/`)**  
  - `SqliteStorage` implements `StorageRead/Write/Tx` traits.  
  - `save_collection` writes `(block_height, tx_index, evm_address, rebaseable)`; `save_last` tracks sync progress.
- **Wallet subsystem (`wallet/`, `commands/tx.rs`, `cli/tx_cmd.rs`)**  
  - Uses Bitcoin Core RPC to manage watch-only wallets, derive addresses, build and sign `register-collection` transactions.  
  - Calls `Brc721Output::new` to embed protocol payloads.
- **REST API (`rest.rs`, `app.rs`, `context.rs`)**  
  - Thin HTTP layer over storage and wallet commands.  
  - Exposes `/collections`, `/collection/{id}`, `/state`, etc., so external operators can query the synced view.

## Data Flow: Register Collection

```
CLI / REST ---> commands::tx::run_register_collection
                    │
                    ▼
             wallet::builder (RPC)
                    │ signed tx containing
                    │ first output:
                    │   OP_RETURN OP_PUSHNUM_15 <payload>
                    ▼
             Bitcoin Core mempool/block
                    │
                    ▼
Scanner fetches block
                    │
                    ▼
Brc721Parser + RegisterCollection digest
                    │
                    ▼
Storage::save_collection (block_height, tx_index, address, rebaseable)
```

- `payload` format is described in [Protocol Messages](Protocol-Messages.md).  
- Once persisted, the collection is immediately queryable via `/collections` or any CLI command that reads storage.

## Resilience Notes

- Scanner commits storage transactions per block. A crash between blocks simply reprocesses the last block because `save_last` is only updated after successful parsing.  
- Wallet commands are isolated from scanning: the RPC client can send transactions even if the scanner is paused, but the collection only shows up after the transaction confirms and the scanner ingests the block.
