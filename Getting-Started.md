# Getting Started

Use this guide to get brc721 running locally, whether you prefer native tooling or Docker. By the end you will have a synced scanner, the REST API online, and the CLI ready for wallet or transaction flows.

## Prerequisites

- Rust toolchain via `rustup` (stable 1.78+ recommended). Verify with `rustc --version`. Installing the `clippy` and `rustfmt` components is helpful for development.
- Cargo (bundled with rustup) and a C toolchain so crates with native deps (rusqlite) can build. On Debian/Ubuntu: `sudo apt install build-essential pkg-config libsqlite3-dev`.
- Bitcoin Core v26 or newer with RPC enabled. You need `bitcoind` plus `bitcoin-cli`.
- Optional: Docker 24+ and the Compose plugin (or Docker Desktop) if you prefer containerized workflows.
- About 2 GB of disk for regtest experimentation; considerably more if you plan to index testnet or mainnet.

## Environment Setup

1. Clone the repository and enter it:
   ```bash
   git clone https://github.com/<org>/brc721.git
   cd brc721
   ```
2. Install/update the Rust toolchain:
   ```bash
   rustup default stable
   rustup component add clippy rustfmt
   ```
3. Create a dotenv file with your Bitcoin RPC credentials. The CLI automatically loads `DOTENV_PATH` (defaults to `.env`) before parsing flags. Example for regtest:
   ```env
   BITCOIN_RPC_URL=http://127.0.0.1:18443
   BITCOIN_RPC_USER=dev
   BITCOIN_RPC_PASS=dev
   BRC721_START_BLOCK=0
   ```
4. Build once to fetch all crates and verify your toolchain:
   ```bash
   cargo build
   ```

See the **Configuration** page for every supported flag, environment variable, and data-directory tweak.

## Quickstart (Native)

The native flow is ideal when you already run Bitcoin Core locally or want tight integration with tooling like `cargo test`.

1. **Boot a regtest node**
   ```bash
   bitcoind -regtest \
     -datadir=.bitcoin-regtest \
     -fallbackfee=0.0001 \
     -server=1 -txindex=1 \
     -rpcallowip=127.0.0.1 \
     -rpcuser=dev -rpcpassword=dev \
     -rpcport=18443 -port=18444 -daemon
   ```
2. **Prime the chain**
   ```bash
   bitcoin-cli -regtest -rpcuser=dev -rpcpassword=dev -rpcport=18443 createwallet default
   bitcoin-cli -regtest -rpcuser=dev -rpcpassword=dev -rpcport=18443 -generate 101
   ```
3. **Point brc721 at regtest**
   ```bash
   cat > .env.regtest <<'EOF'
   BITCOIN_RPC_URL=http://127.0.0.1:18443
   BITCOIN_RPC_USER=dev
   BITCOIN_RPC_PASS=dev
   BRC721_START_BLOCK=0
   BRC721_LOG_FILE=.brc721/regtest/brc721.log
   EOF
   ```
4. **Run the scanner + REST API**
   ```bash
   DOTENV_PATH=.env.regtest cargo run -- \
     --batch-size 10 \
     --confirmations 2 \
     --api-listen 127.0.0.1:8083 \
     serve
   ```
   - `Ctrl+C` triggers a graceful shutdown.
   - Visit `http://127.0.0.1:8083/health` to confirm the API is online.
5. **Try the CLI**
   ```bash
   DOTENV_PATH=.env.regtest cargo run -- wallet generate
   DOTENV_PATH=.env.regtest cargo run -- wallet init --mnemonic "..." --passphrase "secret"
   DOTENV_PATH=.env.regtest cargo run -- tx register-collection --evm-collection-address 0x0123... --rebaseable
   ```

## Quickstart (Docker)

There are two Compose files depending on your goal.

### Full stack (bitcoind mainnet + brc721)

1. Export the RPC credentials you want the containers to share:
   ```bash
   export BITCOIN_RPC_USER=username
   export BITCOIN_RPC_PASS=password
   ```
2. Boot the stack:
   ```bash
   docker compose up -d
   docker compose logs -f app
   ```
   The `app` container runs the compiled `brc721` binary and exposes `127.0.0.1:8083`.
3. Stop everything:
   ```bash
   docker compose down
   ```

### Regtest node only (useful with local cargo run)

1. Start the node:
   ```bash
   docker compose -f docker-compose.testing.yml up -d bitcoind-regtest
   ```
   RPC is bound to `127.0.0.1:18443` with user/pass `dev`.
2. Use the native workflow's steps 3-5, pointing `BITCOIN_RPC_URL` at the container.
3. When finished:
   ```bash
   docker compose -f docker-compose.testing.yml down -v
   ```

## Running the Daemon

- Use `cargo run -- serve` (or `brc721 serve` once built) to start the REST API and scanner together.
- Global flags such as `--confirmations`, `--batch-size`, `--start`, and `--data-dir` work for every mode; see `brc721 --help`.
- Logs default to stderr. Add `--log-file /path/to/brc721.log` or set `RUST_LOG=brc721=debug` for more insight.
- The daemon stores state under `.brc721/<network>/` by default. Use `--reset` if you need to wipe `brc721.sqlite` and rescan from scratch.

## Running the CLI Only

You can invoke wallet or transaction helpers without starting the daemon:

```bash
DOTENV_PATH=.env.regtest cargo run -- wallet address
DOTENV_PATH=.env.regtest cargo run -- wallet balance
DOTENV_PATH=.env.regtest cargo run -- tx send-amount --to bc1... --amount-sat 50000 --passphrase "..."
```

- CLI commands reuse the same global flags/env vars. Ensure `BITCOIN_RPC_URL` targets a node that already knows about your descriptors (usually the one configured during `wallet init`).
- Wallet commands expect `master-key.age` and `wallet.sqlite` to exist under the current network's data directory. If you are starting from scratch, run `wallet generate` and `wallet init` first.
- Transaction commands require available UTXOs in the watch-only wallet; fund it via Bitcoin Core or `bitcoin-cli sendtoaddress`.

## Next Steps

- Review **Configuration** for every flag, env var, and file layout detail.
- Consult **CLI Guide** for a deeper look at wallet and transaction subcommands.
- Explore **REST API** once the server is online to understand supported endpoints.
- Read **Operations and Troubleshooting** for production hardening tips, monitoring ideas, and recovery procedures.
