## Key Management Model
- **Generate a mnemonic:** run `wallet generate --short` for 12 words or `wallet generate` for 24 words. The phrase is printed once—write it down offline since the tool never stores it.
- **Initialize the wallet:** run `wallet init --mnemonic "<words>" [--passphrase "<pass>"]`. The passphrase encrypts your private key on disk and will be required every time you sign a transaction. If you omit `--passphrase`, the CLI asks twice to confirm you typed it correctly.
- **Re-running `wallet init`:** if the wallet already exists, the command simply reconnects to Bitcoin Core and makes sure the watch-only wallet is present. It will not overwrite your stored key material.
- **Signing transactions:** whenever you call `tx send-amount`, `tx register-collection`, or `tx register-ownership`, the CLI asks for the same passphrase (unless you provided it via flag). We decrypt the key only long enough to sign and then clear it from memory.

## Local Storage
- **Location:** all wallet files live under `<data-dir>/<network>/`. With defaults this is `.brc721/regtest/` (or `/testnet`, `/bitcoin`). Each network keeps its own copy so you can safely reuse the same mnemonic on multiple chains.
- **Important files:**
  - `wallet.sqlite` – tracks addresses, change, and other wallet metadata.
  - `master-key.age` – encrypted private key; created once you supply a passphrase.
  - `brc721.sqlite` – broader application data (collections, scanner state).
- **Keep it private:** set the directory permissions so only your user can read it (e.g., `chmod 700 .brc721`). Include `wallet.sqlite` and `master-key.age` in backups if you want the option to restore without typing the mnemonic again.

## Watch-Only Wallet in Core
- During `wallet init` we automatically create a matching watch-only wallet inside Bitcoin Core. It is named after a hash of your descriptors, so importing the same mnemonic on another machine recreates the same Core wallet.
- Core only receives public information; private keys never leave your local disk. Still, protect RPC credentials because anyone with them could broadcast a transaction you already signed.
- If you restore the wallet or move to a new node, run `wallet rescan`. This calls `rescanblockchain 0` so Core replays the entire chain and finds older payments tied to your descriptors.

### Operational commands
- `wallet info` — show your local wallet id and which wallets Core currently has loaded
- `wallet load` — load the watch-only wallet in Core if it exists on disk but isn’t loaded
- `wallet unload` — unload the watch-only wallet from Core (does not delete it)

## Building Transactions
- **Receive funds:** run `wallet address` whenever you need a fresh receiving address. Each call advances the index and is saved to disk, so addresses never repeat after restarts.
- **Send bitcoin:** run  
  `tx send-amount --to <address> --amount-sat <sats> [--fee-rate <btc/kvB>] [--passphrase <pass>]`  
  The optional fee rate maps directly to Bitcoin Core’s `fee_rate` argument, which expects BTC/kvB. If you prefer sat/vB, divide your desired value by 1000 before passing it in.
- **Register a collection:** run  
  `tx register-collection --evm-collection-address 0x... [--rebaseable] [--fee-rate ...] [--passphrase ...]`.  
  The command builds the required `OP_RETURN` output for you.
- **Register ownership:** run  
  `tx register-ownership --collection-id <height:tx_index> --slots <ranges> [--fee-rate ...] [--passphrase ...]`.  
  The command creates an `OP_RETURN` output at `vout=0` and an ownership output at `vout=1` (546 sat), and may add a change output after that.
- Every sending command prints the transaction ID.

## Broadcasting & Monitoring
- **Broadcast:** the CLI hands signed transactions to your Bitcoin Core node via `sendrawtransaction`. No extra steps are needed after the command succeeds.
- **Check balances:** run `wallet balance` to see the same trusted/untrusted/immature numbers that `bitcoin-cli getbalances` would show for the watch-only wallet. If you see error -18 (wallet not loaded), run `wallet load`.
- **Track confirmations:** after sending funds or registering a collection, mine/add blocks on your node and re-run `wallet balance`. Trusted balance increases once the transaction receives enough confirmations.
- **Rescan when needed:** if you suspect Core missed something (new node, restored backup, long downtime), run `wallet rescan` to force a chain-wide scan.

## Security Considerations
- **Store the mnemonic offline and never inside the repository. Anyone with the words and your passphrase can control the wallet.**
- Choose a strong, unique passphrase. Avoid passing it on the command line when sharing shells or logs; rely on the interactive prompt where possible.
- Lock down the entire `.brc721/<network>/` directory (e.g., `chmod 700 .brc721`) so no other account on the machine can inspect `wallet.sqlite`, `master-key.age`, or any related backups.
- Keep your Bitcoin Core RPC endpoint private (bind to localhost or use a firewall) and guard `rpcuser/rpcpassword` or cookie files carefully.
- Do not copy `wallet.sqlite` between machines while both wallets are active; address indexes could diverge and cause missing funds or duplicate addresses.

## Recovery Procedures
- **New machine:** install the app, configure RPC, then run `wallet init --mnemonic "<words>" --passphrase "<pass>"`. Follow up with `wallet rescan` so Core rediscovers past activity.
- **Have the files but not the mnemonic:** copy `wallet.sqlite` and `master-key.age` into the new `.brc721/<network>/` folder. Any wallet command will prompt for the passphrase and continue where you left off. Without the passphrase, the encrypted key cannot be recovered.
- **Verify after recovery:** run `wallet address` a few times and confirm the addresses match what you expect. If they look unfamiliar, ensure you restored the correct network directory and ran a rescan.
- **Watch-only wallet missing in Core:** run `wallet load`. If the wallet was never created on this node, run `wallet init` again with your mnemonic and passphrase; then run `wallet rescan`.
- **Need more than 1,000 addresses:** by default we pre-import descriptors covering the first 1,000 addresses in each branch. If you exceed that, use `bitcoin-cli -rpcwallet=<wallet_id> importdescriptors ...` with a higher `range`, or manually edit the descriptor import to widen the gap limit.
