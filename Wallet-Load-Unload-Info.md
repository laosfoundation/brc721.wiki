# Wallet lifecycle: info, load, unload

This page documents the operational commands that manage the watch-only wallet inside Bitcoin Core.

- `wallet info` - show local wallet id and the set of wallets currently loaded in Core.
- `wallet load` - load the watch-only wallet in Core if it exists on disk but is not loaded.
- `wallet unload` - unload the watch-only wallet from Core (does not delete it).

## When to use these

- You see: Requested wallet does not exist or is not loaded (-18)
  - Run `wallet load` to attach the watch-only wallet that was previously created.
- You moved nodes or restarted Core and lost the loaded-wallet set
  - Run `wallet load` to re-attach (if the wallet exists on disk).
- You want to temporarily detach the wallet from Core
  - Run `wallet unload`.

## Details

- The watch-only wallet name is a deterministic id derived from your descriptors.
- `wallet load` uses Core calls: listwalletdir then loadwallet (only if present on disk and not already loaded).
- `wallet unload` uses unloadwallet only when the wallet is currently loaded.
- `wallet info` shows:
  - Local wallet id (derived from the local wallet.sqlite)
  - Bitcoin Core loaded wallets (listwallets)

## Examples

Show info:

```
brc721 wallet info
```

Load the watch-only wallet:

```
brc721 wallet load
```

Unload the watch-only wallet:

```
brc721 wallet unload
```

## Troubleshooting

- If wallet load says nothing and balance still returns -18:
  - Ensure the wallet was created at least once with `wallet init` using your mnemonic and passphrase.
  - If you suffered local data loss, you can recreate the same wallet id with:
    - `brc721 wallet init --mnemonic "<words>" --passphrase "<pass>"`
    - Then run `brc721 wallet rescan` so Core rediscovers history.
- If Core is on a different network than your local wallet (for example, testnet vs mainnet), the wallet id will differ or the node will refuse to load. Verify the network in app logs and your node's chain.
