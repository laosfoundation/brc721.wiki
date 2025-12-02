Welcome! This wiki focuses on the handful of docs you need most often when running the `brc721` daemon: how to boot it, how to configure it, how to drive wallets, and how to call the REST API.

## Project Status

- Experimental software; expect occasional breaking changes.
- Works with Bitcoin Core mainnet, testnet, signet, and regtest (auto-detected).
- Stores state in `.brc721/<network>/` (SQLite + wallet files). Back up that folder if you care about data.

## Contributing

- Keep wiki edits ASCII-only.
- Reference other pages with relative links so the GitHub UI stays consistent.
- Note behavior differences if your instructions apply only to a specific commit or release.

## Reference

- Architecture covers the main subsystems, their responsibilities, and how data flows through the daemon.
- Protocol Messages explains how the `OP_RETURN` payload is structured, byte by byte.
- Wallet Guide provides end-to-end wallet usage.
- Wallet lifecycle: info, load, unload explains how to attach or detach the Core watch-only wallet and resolve -18 errors.

Thanks for keeping the docs tidy and useful for the next operator who visits.
