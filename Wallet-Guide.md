# Wallet Guide

_Capture how the embedded wallet works, how keys are stored, and how it collaborates with Bitcoin Core._

## Key Management Model
- `wallet generate` uses `bdk_wallet::bip39` plus `OsRng` entropy to emit a 12-word mnemonic by default (`--short`), or 24 words when omitted. The CLI prints the phrase to stdout—copy it offline, the tool never persists the mnemonic for you.
- `wallet init --mnemonic "<words>"` is mandatory for the first run. The mnemonic must be English BIP-39; we currently derive the seed with an empty BIP-39 passphrase. When the wallet already exists, re-running the command simply re-configures the watch-only Core wallet and exits safely.
- Passphrases protect the master private key at rest. The CLI accepts `--passphrase <value>` for non-interactive usage; otherwise it double-prompts via `prompt_passphrase()` and refuses to continue if the entries do not match. We wrap the passphrase in `age::secrecy::SecretString` so it never leaks through debug logs or accidental clones.
- `Brc721Wallet::create` converts the mnemonic into a `Network`-specific `Xpriv`, feeds it into BDK’s `Bip86` template (taproot descriptors for external and internal keychains), and hands the descriptors to both the local wallet database and the Core watch-only wallet. The same descriptors deterministically produce the wallet identifier (SHA-256 of external+internal descriptors), so the Core wallet name stays stable for a given mnemonic+network pair.
- Signing happens through `Signer::sign`. At sign time we decrypt the stored master key with the user-supplied passphrase, build a throwaway BDK wallet in-memory, and let it sign the PSBT. The passphrase is never cached beyond that call.

## Local Storage
- Data lives under `<cli --data-dir>/<network>/`. With the defaults this becomes `.brc721/regtest/` (or `/testnet`/`/bitcoin` as appropriate). The network suffix prevents mainnet/testnet collisions even if you re-use the same mnemonic.
- `wallet.sqlite` is created by `LocalWallet::create` (`bdk_wallet::PersistedWallet`). It tracks descriptor metadata, address indexes, and script caches. Persisting after every `reveal_next_payment_address()` call means addresses never repeat across restarts.
- `master-key.age` sits next to the database and contains the master `Xpriv` encrypted with `age` + `scrypt`. The file only appears once a passphrase has been provided; attempting to re-run `wallet init` without removing it will fail early to avoid overwriting the key material.
- The broader application state (`brc721.sqlite`, logs, etc.) shares the same directory tree, so standard filesystem permissions (0700 suggested) protect both wallet and scanner state.

## Watch-Only Wallet in Core
- `RemoteWallet::setup` is invoked by `wallet init` (and every CLI command that loads the wallet). It first checks `listwallets`; if the hashed wallet id already exists the call is a no-op, keeping the process idempotent.
- For a first-time setup we call `createwallet <wallet_id> true true "" false true`, which yields a descriptor-only, blank, private-key-disabled Core wallet. The watch-only wallet name matches the SHA-256 identifier mentioned above, so regenerating descriptors on another host recreates the same Core wallet.
- Immediately after creation we import two descriptors via `importdescriptors`: external receiving (`internal: false`) and internal/change (`internal: true`) with ranges `[0, 999]`, `active: true`, and `timestamp: "now"`. The limited range covers up to 1,000 addresses per branch; extend the range manually if you need more gap.
- Because we import with `timestamp: "now"`, historical funds require a rescan. Run `wallet rescan` (wraps `rescanblockchain 0`) whenever you recover from backup or suspect Core missed transactions.

## Building Transactions
- Payment flows (`tx send-amount`) call `Brc721Wallet::build_payment_tx`. The watch-only Core wallet runs `walletcreatefundedpsbt`, selecting UTXOs, attaching change outputs, and optionally honoring `--fee-rate`. The CLI advertises sat/vB, but Core interprets `fee_rate` as BTC/kvB; until we add explicit conversion, supply the Core-native decimal value if you need exact control.
- Collection registration and any custom `OP_RETURN` payloads run through `build_tx`. We pass a pre-built `TxOut` (typically produced by `Brc721Output::new(...).into_txout()`) into `create_psbt_from_txout`. The method first asks Core to fund a dummy payload, then swaps the dummy OP_RETURN script for the real script and moves it to index 0 so the commit appears first in the final transaction.
- Both builders return unsigned PSBTs to `Signer::sign`, which decrypts `master-key.age`, instantiates a temporary BDK wallet, signs the PSBT, and calls `psbt.finalize_mut()`/`psbt.extract()` where needed. The caller supplies the passphrase either through `--passphrase` or a single interactive prompt (`prompt_passphrase_once()`), so automated environments can still run without TTY access.

## Broadcasting & Monitoring
- Signed transactions go out through `RemoteWallet::broadcast`, which creates a root RPC client (not the watch-only subwallet) and calls `sendrawtransaction`. Broadcasting outside the watch-only wallet avoids issues with limited RPC permissions on the descriptor wallet.
- `wallet balance` is a thin wrapper over `RemoteWallet::balances()`, so the output mirrors `bitcoin-cli getbalances` (`mine.trusted`, `mine.untrusted_pending`, `mine.immature`, plus optional `watchonly`). Because the watch-only wallet leverages descriptors, Core tracks change outputs automatically.
- Use `wallet rescan` whenever you import descriptors onto a new Core node or if you deleted the watch-only wallet and recreated it—our command just forwards to `rescanblockchain` with a start height of 0 so nothing is missed.

## Security Considerations
- Keep mnemonics offline. The CLI prints them once and never stores them. Anyone with the words plus the passphrase can sign spend transactions.
- The encryption passphrase is the last line of defense: it protects `master-key.age` using `age` + `scrypt`. Favor long, unique phrases and avoid passing them via shell history unless necessary; when you must, use `STDIN` prompts rather than `--passphrase`.
- `SecretString` zeroizes passphrases on drop and prevents accidental logging, but it does not prevent clipboard leaks or shell history—treat CLI environments as sensitive.
- The watch-only Core wallet contains only public descriptors, yet RPC credentials still grant spend authority once a signed transaction is handed in. Run Core on the same host when possible, restrict RPC binds, and set strong `rpcuser/rpcpassword` or cookie permissions.
- Avoid sharing `wallet.sqlite` between machines while both are live; concurrent writes can corrupt the SQLite backing store and cause address index divergence.

## Recovery Procedures
- **Full restore (new machine):** install the app, copy your mnemonic, and run `wallet init --mnemonic "<words>" --passphrase "<pass>"` pointing at the same network. This recreates `wallet.sqlite`, re-encrypts `master-key.age`, and re-imports descriptors into Core. Follow up with `wallet rescan` to make Core replay historical blocks.
- **Recovering without the mnemonic backup:** copy `wallet.sqlite` plus `master-key.age` from your old data directory. Run any wallet command, supply the passphrase when prompted, and we will reuse the existing files. Without the passphrase you cannot decrypt the master key—there is no backdoor.
- **Verifying addresses after restore:** run `wallet address` several times and compare the outputs with previously known receive addresses. Because `LocalWallet` tracks indexes, you should see the next unused address; a mismatch indicates you copied the wrong network directory or skipped the rescan.
- **Watch-only wallet lost on Core:** delete nothing locally; just rerun `wallet init` (or any wallet subcommand) and it will detect the missing Core wallet, call `setup_watch_only`, and re-import descriptors. Issue `wallet rescan` afterwards to sync historical activity.
- **Extending descriptor range:** if you have used more than 1,000 addresses on either branch, run `bitcoin-cli -rpcwallet=<id> importdescriptors ...` manually with a larger `range`. Keep the CLI and wiki in sync until we expose this as a first-class flag.
