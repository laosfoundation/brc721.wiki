# Architecture

_Explain how the system is put together so new contributors can orient themselves quickly._

## Runtime Overview
- Placeholder for a diagram narrative: CLI entry → Context → App → Core loop + REST server.

## Core Components
### Scanner
- Describe the synchronous Bitcoin RPC wrapper, confirmation window, and batching strategy.
### Parser
- Outline `Brc721Parser`, message decoding, and how collection registrations are digested.
### Core Loop
- Placeholder for transaction handling, block-level commits, and shutdown coordination.
### Storage
- Reference the SQLite-backed `Storage` trait implementation and transactional boundaries.
### REST API
- Describe the Axum-powered service, shared state, and graceful shutdown token.
### Wallet Subsystem
- Brief note to explain `Brc721Wallet`, local keystore, and Core watch-only integration.

## Data Flow
- Section reserved for end-to-end sequence diagrams from block ingestion to API responses.

## Concurrency & Shutdown
- Outline the use of `tokio::spawn`, `spawn_blocking`, and `CancellationToken`.

## Extension Points
- Placeholder for future parser commands, additional storage layers, or API routes.

## Deployment Considerations
- Space to mention containerization, scaling the REST API, and operational footprints.

