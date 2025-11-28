# Architecture

This page summarizes the moving parts that make `brc721` work: how the daemon consumes Bitcoin Core data, processes protocol messages, persists state, and exposes wallet + HTTP surfaces. It focuses on the high-level responsibilities rather than implementation details.

## High-Level View

```mermaid
flowchart LR
    Core["Bitcoin Core\n(main/test/reg)"] -- "JSON-RPC (blocks, mempool,\nwallet ops)" --> Scanner["Data Scanner"]
    Scanner -- "stream blocks" --> Parser["Protocol Parser"]
    Parser -- "validated payloads" --> Storage["State Storage"]
    Storage --> Interfaces["Operator Interfaces\n(HTTP + CLI)"]
    Interfaces -. "control plane" .-> Wallet["Wallet & Tx Builder"]
    Wallet -- "RPC calls" --> Core
    Wallet -. "payload builder" .-> Parser
```

Core ideas:

- **Single source of truth** is on Bitcoin: the scanner consumes confirmed blocks and hands each first-output `OP_RETURN` to the parser.
- **Stateless parser** enforces the byte-level invariants (command id, data length, flags) before passing data to storage.
- **Storage layer** (an embedded SQLite database) persists decoded collections and the last processed block height so the scanner can resume.
- **Wallet and CLI** reuse Bitcoin Core RPC for building/sending transactions and share the same data structures as the parser. REST handlers wrap those functions for remote control.

## Components

- **Data scanner**  
  Polls the connected Bitcoin node, streams new blocks, and tracks the last processed height so the daemon can resume smoothly after interruptions.
- **Protocol parser**  
  Filters each transaction’s first output for the `OP_RETURN` pattern, decodes the payload into a typed command, and validates byte-level rules before handing data downstream.
- **State storage**  
  Persists decoded collections and checkpoint metadata (block height + hash). Any failure during parsing aborts the current block so it can be retried safely.
- **Wallet & transaction builder**  
  Wraps Bitcoin Core wallet RPCs to manage keys, craft protocol outputs, and broadcast transactions that register collections.
- **Operator interfaces**  
  Provide CLI commands and HTTP endpoints so humans or services can trigger wallet actions and query the current replicated state.

## Data Flow: Register Collection

```mermaid
sequenceDiagram
    participant Operator as CLI / REST client
    participant TxBuilder as Tx command layer
    participant Wallet as Wallet subsystem
    participant Core as Bitcoin Core
    participant Scanner as Block scanner
    participant Parser as Protocol parser
    participant Storage as State store

    Operator->>TxBuilder: Submit register-collection request
    TxBuilder->>Wallet: Build & sign tx (OP_RETURN payload)
    Wallet->>Core: Broadcast raw transaction
    Core-->>Scanner: Include tx in confirmed block
    Scanner->>Parser: Pass first-output payload
    Parser->>Storage: Persist block height, tx index, address, rebase flag
    Storage-->>Operator: Collection appears in queries
```

- Once persisted, the collection is immediately available to operator queries over HTTP or the CLI.

## Resilience Notes

- Scanner commits storage transactions per block. A crash between blocks simply reprocesses the last block because `save_last` is only updated after successful parsing.  
- Wallet commands are isolated from scanning: the RPC client can send transactions even if the scanner is paused, but the collection only shows up after the transaction confirms and the scanner ingests the block.
