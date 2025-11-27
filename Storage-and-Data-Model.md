# Storage & Data Model

_Document how protocol data is persisted and queried._

## Storage Abstractions
- Describe `StorageRead`, `StorageWrite`, `StorageTx`, and how they gate SQLite usage.

## Database Schema
- Section for enumerating tables (`chain_state`, `collections`) and their columns.

## Chain State Tracking
- Placeholder for detailing how the last processed block height/hash is maintained.

## Collections Table
- Outline how `height:txIndex` keys, EVM addresses (H160), and `rebaseable` flag are stored.

## Transactions & Consistency
- Space to explain WAL mode, BEGIN IMMEDIATE, and commit semantics per batch of blocks.

## Schema Versioning
- Placeholder for PRAGMA `user_version`, migrations, and the `--reset` workflow.

## Data Access Patterns
- Document how REST endpoints and CLI commands query collections or last block state.

## Backup & Restore
- Section to capture recommendations for copying the SQLite file and handling corruption.

