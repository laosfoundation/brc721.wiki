# brc721 Wiki

Welcome to the living guide for running and operating the `brc721` daemon - the experimental implementation of the BRC-721 protocol that scans Bitcoin Core, stores collections in SQLite, and exposes wallet plus REST tooling for managing NFTs on Bitcoin.

## What You'll Find Here

- [Overview](Overview.md) - background on the protocol, architecture, and why the project exists.
- [Getting Started](Getting-Started.md) - practical bootstrap steps for native and Docker setups.
- [Configuration](Configuration.md) - every CLI flag, environment variable, data-directory detail, and security tip.
- [CLI Guide](CLI-Guide.md) - wallet and transaction subcommands, arguments, and sample flows.
- [REST API](REST-API.md) - HTTP endpoints for querying chain state or collections once the daemon is serving.
- [Architecture](Architecture.md) - scanner, parser, storage, and REST components, including how they interact.
- [Storage and Data Model](Storage-and-Data-Model.md) - schema reference for SQLite plus invariants used by the parser.
- [Testing and Development](Testing-and-Development.md) - integration tests, helpful scripts, and linting guidance.
- [Operations and Troubleshooting](Operations-and-Troubleshooting.md) - production concerns, monitoring hooks, and recovery playbooks.
- [Glossary and References](Glossary-and-References.md) - concise definitions and links to external specs like the BRC-721 paper.

## Quick Entry Points

1. **Just want to try it?** Start with [Getting Started](Getting-Started.md) and follow the native regtest or Docker quickstart.
2. **Need to customize?** Jump to [Configuration](Configuration.md) for flags, env vars, logging, and security-sensitive storage.
3. **Building tooling?** Combine [REST API](REST-API.md) with the [Storage](Storage-and-Data-Model.md) section to integrate collections into your app.

## Project Status

- **Software maturity:** experimental; expect breaking changes while the protocol and implementation evolve.
- **Networks supported:** detects mainnet, testnet, signet, and regtest automatically via Bitcoin Core RPC.
- **Primary storage:** local SQLite database (`brc721.sqlite`) plus descriptor wallet metadata (`wallet.sqlite`); plan capacity accordingly.
- **Support:** for issues or feature ideas, open a GitHub issue or PR; the wiki documents the current behavior but not future guarantees.

## Contributing

See [Testing and Development](Testing-and-Development.md) for the dev loop. When updating docs:

1. Keep content ASCII-friendly (matches the repo's convention).
2. Reference other wiki pages using relative links, as shown above.
3. Note the brc721 CLI version or commit when describing behavior that may change later.

Thanks for spending time with brc721-please keep the wiki up to date as you discover new workflows, edge cases, or fixes.
