# Getting Started

The quickest path to a running `brc721` instance is a local regtest setup. This page keeps the steps short; see the other wiki pages when you need extra knobs or background.

## Prerequisites

- Rust toolchain via `rustup` (stable 1.78+). Verify with `rustc --version`.
- Cargo (bundled with rustup) plus a C compiler and SQLite headers (`build-essential`, `libsqlite3-dev`, etc.).
- Either:
  - Bitcoin Core v26+ installed locally, or
  - Docker + Docker Compose to run the bundled containers.
- `curl` for quick REST checks (optional but handy).

## Native Quickstart (Regtest)

1. **Clone and enter the repo**
   ```bash
   git clone https://github.com/laosfoundation/brc721.git
   cd brc721
   ```
2. **Start a regtest bitcoind**
   ```bash
   bitcoind -regtest -daemon \
     -server=1 -txindex=1 \
     -rpcuser=dev -rpcpassword=dev \
     -rpcport=18443 -rpcallowip=127.0.0.1
   bitcoin-cli -regtest -rpcuser=dev -rpcpassword=dev -rpcport=18443 createwallet default
   bitcoin-cli -regtest -rpcuser=dev -rpcpassword=dev -rpcport=18443 -generate 101
   ```
3. **Create a basic dotenv file**
   ```env
   # .env.regtest
   BITCOIN_RPC_URL=http://127.0.0.1:18443
   BITCOIN_RPC_USER=dev
   BITCOIN_RPC_PASS=dev
   BRC721_START_BLOCK=0
   ```
4. **Run the daemon**
   ```bash
   DOTENV_PATH=.env.regtest cargo run -- serve
   ```
5. **Verify it works**
   ```bash
   curl -s http://127.0.0.1:8083/health
   ```

That's enough to begin experimenting. When you need wallet commands, run `cargo run -- wallet <subcommand>` with the same `DOTENV_PATH`.

## Docker Quickstart

1. **Spin up bitcoind only (for use with local Cargo):**
   ```bash
   docker compose -f docker-compose.testing.yml up -d bitcoind-regtest
   ```
   RPC is exposed on `127.0.0.1:18443` with user/pass `dev`. Reuse the dotenv file from the native flow and run `cargo run -- serve`.

2. **Full stack (bitcoind + brc721 inside containers):**
   ```bash
   docker compose up -d
   docker compose logs -f app
   ```
   The REST API listens on `127.0.0.1:8083`. Stop everything with `docker compose down`.

## Next Steps

- Need knobs for production? Read [Configuration](Configuration.md).
- Want wallet details? Head to the [Wallet Guide](Wallet-Guide.md).
- Building integrations? See the [REST API](REST-API.md) overview.
