# Configuration

_Centralize every knob: CLI flags, environment variables, data-dir layout, and logging._

## Configuration Sources
- Placeholder explaining precedence between CLI flags, env vars, `.env`, and defaults.

## CLI Flags
- Space to table out `--start`, `--confirmations`, `--batch-size`, `--reset`, `--data-dir`, `--api-listen`, etc.

## Environment Variables
- Section for `BITCOIN_RPC_URL`, `BITCOIN_RPC_USER/PASS`, `BITCOIN_RPC_COOKIE`, `BRC721_DB_PATH`, `BRC721_API_TOKEN`, and logging variables.

## Data Directory Layout
- Describe how `Context` appends the detected network (e.g., `.brc721/regtest/`) and what files live there.

## Logging & Tracing
- Placeholder for configuring tracing subscribers, log file rotation, and env filters.

## Security-Sensitive Values
- Section for documenting passphrase handling, auth tokens, and recommended storage practices.

## Configuration Examples
- Slots for sample `.env` snippets for mainnet/testnet/regtest.

