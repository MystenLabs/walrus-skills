---
name: walrus-cli
description: >
  Explains how to install, configure, and run the `walrus` command-line client for
  storing, reading, and managing blobs on Walrus. Use when the user asks how to
  install the Walrus CLI (suiup), set up client_config.yaml, run walrus store,
  walrus read, walrus blob-status, walrus info, walrus health, or walrus get-wal,
  get WAL tokens on testnet or mainnet, switch contexts between testnet and mainnet,
  script or parse CLI output (--json, walrus json), set gas budgets or wallets, or
  debug upload failures and logging. For extend/delete/share details see
  walrus-blob-lifecycle; for quilts see walrus-quilts.
---

# Walrus CLI

If you are unsure about a flag, fetch https://docs.wal.app/docs/walrus-client/walrus-cli or run `walrus <cmd> --help`.

Related skills: `walrus-blob-lifecycle` (extend/delete/burn/share, large uploads), `walrus-quilts` (store-quilt/read-quilt), `walrus-http-api`, `walrus-ts-sdk`, `walrus-data-security` (encryption).

## Installation

```sh
curl -sSfL https://raw.githubusercontent.com/Mystenlabs/suiup/main/install.sh | sh
suiup install sui
suiup install walrus
suiup update walrus             # upgrade
suiup install walrus@testnet    # network-specific build (walrus@mainnet / walrus@testnet)
```

Verify the install with `walrus --help`. If you see `command not found` or `spawn walrus ENOENT`, add `~/.suiup/bin` to PATH. Do not use `suiup switch walrus 1.48.1`; select a network build with `walrus@<network>`.

## Configuration

Download the config:

```sh
curl --create-dirs https://docs.wal.app/setup/client_config.yaml \
  -o ~/.config/walrus/client_config.yaml
```

The CLI looks for the config in the current directory, `$XDG_CONFIG_HOME/walrus/`, `~/.config/walrus/`, or `~/.walrus/`. Without a config it errors. Overrides:
- `--config <PATH>` for the config file.
- `--wallet <PATH>` for the Sui wallet config.
- `--context <NAME>` to choose a context, e.g. `testnet` or `mainnet`. Contexts live under `contexts:`.

The `system_object`, `staking_object`, `n_shards` (1000), and `rpc_urls` values are in the default config and in `walrus info --json`.

## Storing blobs

```sh
walrus store myfile.png --epochs 30
walrus store *.png --epochs 10                      # multiple files / globs
walrus store myfile.png --epochs 30 --permanent     # cannot be deleted before expiry
walrus store myfile.png --epochs 5 --upload-relay https://relay.example.com
walrus --context testnet store myfile.png --epochs 5
```

Storing costs WAL, and every transaction costs SUI for gas.

Lifetime is required (no default). Pick one of:
- `--epochs <N>`: max 53 (about 2 years), or `--epochs max`.
- `--earliest-expiry-time <TIME>`: RFC 3339 or a relaxed format such as `2025-06-20 15:00:00`.
- `--end-epoch <N>`.

A blob expires at the **start** of its end epoch, so `--epochs 1` just before an epoch change expires almost immediately. Testnet epochs are shorter than mainnet's 14 days; check the current duration with `walrus info`.

Blobs are deletable by default. Add `--permanent` to prevent deletion before expiry.

All blobs are public, so encrypt sensitive data first.

The client avoids redundant work:
- The store stops with nothing uploaded and no new object (`AlreadyCertified`) only if you store with `--permanent` and the blob is already certified as permanent with enough lifetime, or your wallet already owns a certified blob object for it of the same kind (deletable or permanent) with enough lifetime. If that owned blob's lifetime is too short, the client extends it instead of registering a new one. `--force` skips the status check and ignores owned certified blobs, so it always creates a new certification.
- Otherwise, if the blob is already certified network-wide (for example a deletable blob owned by someone else, or a permanent blob when you store a deletable one), the client registers a new blob object and pays for its storage, but skips sending slivers and only collects the certificate.
- It reuses a suitable storage resource already in your wallet instead of buying a new one.

## Reading blobs

```sh
walrus blob-status --blob-id <BLOB_ID>
walrus blob-status --file myfile.png            # derives the blob ID by re-encoding
walrus blob-status --blob-id <BLOB_ID> --timeout 5s   # default timeout is 1s per node
walrus read <BLOB_ID>                           # writes to stdout
walrus read <BLOB_ID> --out output.dat
```

The default consistency check is the performant one. Use `--strict-consistency-check` for the full check, or `--skip-consistency-check` when the writer is trusted.

Blob ID and object ID are different things:
- Blob ID is the content hash in URL-safe base64, passed as `--blob-id`.
- The Sui object ID is `0x…` hex, passed as `--blob-obj-id` or `--object-id`.

Check `--help` to see which one a command takes.

## Scripting: JSON output

To get JSON output from any command, add `--json`:

```sh
walrus store myfile.png --epochs 5 --json
```

Full JSON mode:

```sh
walrus json '{
  "config": "path/to/client_config.yaml",
  "command": { "store": { "files": ["README.md", "LICENSE"], "epochs": 100 } }
}'
walrus json '{"command": {"read": {"blobId": "4BKcDC0Ih5RJ8R0tFMz3MZVNZV8b2goT6_JiEEwNHQo"}}}'
echo '{...}' | walrus json      # no argument: reads the JSON from stdin
```

JSON mode rules:
- Options use camelCase instead of kebab-case (`blob-status` → `blobStatus`).
- Global options (`config`, `context`, `wallet`, `gasBudget`) sit at the root next to `command`.
- Output is JSON and can be piped to `jq`.
- On failure, a human-readable error goes to stderr and the exit code is non-zero.

## Getting WAL and SUI

On Testnet, exchange SUI for WAL at 1:1:

```sh
sui client faucet                                   # get testnet SUI
walrus get-wal --context testnet                    # default: 0.5 SUI (500,000,000 MIST)
walrus get-wal --context testnet --amount 1000000000
walrus get-wal --exchange-id <OBJECT_ID>            # specific exchange object
```

`get-wal` works on **Testnet only**. On Mainnet it fails with `The object ID of an exchange object must be specified ... this command is only available on Testnet`. Get Mainnet WAL from an exchange that lists it, or by transfer from an address that holds it. Do not use third-party WAL faucets: they can hand out WAL from a package the client rejects.

The error `Cannot find gas coin for signer address` means the wallet has no SUI.

Walrus has no transfer command. Move WAL with `sui client`:

```sh
sui client balance ADDRESS --coin-type WAL_COIN_TYPE --with-coins --json   # coinType ends ::wal::WAL
sui client merge-coin --primary-coin LARGEST_WAL_COIN_ID --coin-to-merge OTHER_WAL_COIN_ID
sui client transfer --object-id WAL_COIN_ID --to RECIPIENT_ADDRESS --gas-budget 10000000
```

Notes on transfers:
- Transfers move whole coin objects. To send an exact amount, split a coin in a programmable transaction block.
- The recipient needs SUI for gas.

## System info and network health

`walrus info` shows the epoch, epoch duration, storage price, write fee, and max epochs (53). Add `--json` for JSON output. Narrower views: `walrus info epoch`, `walrus info committee`, `walrus info bft` (tolerated faults f, quorum 2f+1, minimum correct shards n-f), and `walrus info coin` (the WAL StructTag).

If uploads fail intermittently, suspect unreachable storage nodes before the client config:

```sh
walrus health --committee
walrus health --committee --sort-by status --json   # --detail, --active-set, --node-ids, --node-urls
```

Faults are counted in shards. With `f = (n-1)/3`:
- A write certifies with `n - f` shards (667 of 1,000).
- A read reconstructs with `n - 2f` shards (334 of 1,000).

Interpreting the healthy-shard count:
- Well above `n - f`: upload normally.
- Just above: expect intermittent failures.
- Below: writes cannot certify, so wait rather than retry.

## Other options

- `--gas-budget <MIST>`: maximum SUI to spend. It is estimated automatically if omitted.
- Logging: `RUST_LOG=walrus=debug walrus store …`. Use `trace` for more detail; the default level is info.
- Shell completions: `walrus completion bash|zsh|fish`.
- Storage pools are not a CLI feature; `walrus store` has no pool flag. See `walrus-blob-lifecycle`.
- Delete removes slivers only from current and future storage nodes, and does not make data unavailable if someone else stored the same blob.
