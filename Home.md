# brc721 Wiki

Welcome! This wiki focuses on the handful of docs you need most often when running the `brc721` daemon: how to boot it, how to configure it, how to drive wallets, and how to call the REST API.

## What's Here

- [Getting Started](Getting-Started.md) - the short path to a working regtest or Docker setup.
- [Configuration](Configuration.md) - every CLI flag, environment variable, and data-directory detail.
- [Wallet Guide](Wallet-Guide.md) - how mnemonics, encrypted keys, and Bitcoin Core's watch-only wallet fit together.
- [REST API](REST-API.md) - the HTTP surface for health, sync state, and registered collections.

## Quick Entry Points

1. **Spin it up:** follow [Getting Started](Getting-Started.md) to run the scanner + API in minutes.
2. **Tune it:** use [Configuration](Configuration.md) when you need custom data dirs, logging, or security notes.
3. **Automate it:** pair [Wallet Guide](Wallet-Guide.md) with [REST API](REST-API.md) to build higher-level tooling.

## Project Status

- Experimental software; expect occasional breaking changes.
- Works with Bitcoin Core mainnet, testnet, signet, and regtest (auto-detected).
- Stores state in `.brc721/<network>/` (SQLite + wallet files). Back up that folder if you care about data.

## Contributing

- Keep wiki edits ASCII-only.
- Reference other pages with relative links so the GitHub UI stays consistent.
- Note behavior differences if your instructions apply only to a specific commit or release.

Thanks for keeping the docs tidy and useful for the next operator who visits.
