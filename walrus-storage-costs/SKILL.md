---
name: walrus-storage-costs
description: >
  Explains Walrus storage pricing and estimates costs under the dual-token model
  (WAL for storage, SUI for gas). Use when the user asks how much it costs to store
  data on Walrus (e.g. "1 GB for a year"), how to estimate or check cost before
  uploading, why a small file or JSON blob costs as much as a large one, what the
  per-blob metadata overhead or erasure-coding overhead is, how epochs map to
  months, or mentions walrus info, walrus store --dry-run, the cost calculator,
  write fees, storage fund deposits/refunds, quilts, or storage reuse for cost savings.
---

# Walrus Storage Costs

Sources: https://docs.wal.app/docs/system-overview/storage-costs and https://costcalculator.wal.app/. Pricing changes, so for current numbers use `walrus info` or the calculator. Do not quote fixed WAL prices.

## Dual-token model

Every store needs **both** tokens in the wallet:

| Token | Pays for | Charged |
|-------|----------|---------|
| **WAL** | Storage space on Walrus nodes for the *encoded* blob | Per store and extend |
| **SUI** | Sui gas to reserve space, register the blob, and certify it | Per transaction (up to 3 per store) |

The blob's Sui object also deposits SUI into the Sui storage fund. Most of that deposit is refunded when the object is deleted (`walrus delete`, or `walrus burn-blobs --all-expired` for expired blobs).

On testnet, get SUI from `sui client faucet`, then exchange Testnet SUI for Testnet WAL with `walrus get-wal`.

## WAL cost

1. **Storage** = `encoded_size × price_per_unit × epochs`
   - `encoded_size` is about **4.5×** the raw size (erasure coding) plus about **64 MB** of fixed per-blob metadata. Cost follows the encoded size, not the raw size.
   - `price_per_unit` is the price per encoded storage unit (1 MiB) per epoch. Check `walrus info`.
2. **Write fee**: a one-time fee per upload, proportional to encoded size and independent of epochs.

Do not forget the write fee: it is charged on every upload, separately from the storage cost.

## Per-blob metadata overhead (~64 MB)

| Blob size | Encoded (approx) | Metadata share of cost |
|-----------|------------------|------------------------|
| 1 KB | ~64 MB | ~99.99% |
| 1 MB | ~68.5 MB | ~93% |
| 10 MB | ~109 MB | ~59% |
| 100 MB | ~514 MB | ~12% |
| 1 GB | ~4.6 GB | ~1.4% |

The metadata dominates for small blobs. That is why a 1 KB JSON file costs about the same as a ~64 MB file. For many small files, use **quilts** (see `walrus-quilts`): they batch the files into one storage unit and amortize the overhead across all of them.

## Epochs

- Mainnet epoch = **14 days (2 weeks)**. Testnet epochs vary and are shorter.
- Maximum storage is **53 epochs** (~2 years on mainnet). Renew with `walrus extend`.
- Convert to months: `months = epochs × 14 / 30`. One year on mainnet is about 26 epochs. Budget in months and confirm the epoch duration with `walrus info`.

## Estimating cost

Default order: dry-run the actual upload, read the current parameters from `walrus info`, and use the calculator for quick what-ifs.

```sh
walrus store --dry-run myfile.dat --epochs 10   # encoded size + cost, no tx, no tokens spent
walrus info --json                              # price per encoded unit, write fee, current epoch, epoch duration, max epochs ahead
```

- Web: [Walrus Cost Calculator](https://costcalculator.wal.app/). Enter the file size and duration to get the WAL cost.
- TypeScript: `WalrusClient` has a `storageCost` method. Check its signature in the [TypeDocs](https://sdk.mystenlabs.com/typedoc/classes/_mysten_walrus.WalrusClient.html) first.
- By hand (docs estimate in USD; storage is priced at a fixed USD rate and paid in WAL):

```text
encoded_size_GB  = 4.5 * original_size_GB + 0.064
monthly_cost_USD = encoded_size_GB * 0.023
```

Example: 600 files of 10 KiB stored separately carry ~38.4 GB of overhead in total, about $0.88/month for 6 MB of data. As one quilt the same files take ≈0.09 GB, about $0.002/month. The docs measured a 409x saving here and 13x at 1 MiB per file. Above ~1 MiB per file the saving shrinks quickly.

## Cost optimization

| Strategy | Effect | When |
|----------|--------|------|
| Quilts | Up to 99% savings | Many files <10 MB |
| Reuse storage resources | No new storage purchase | Automatic in the CLI when the wallet holds suitable resources |
| `walrus burn-blobs --all-expired` | Reclaims the SUI storage-fund deposit | After blobs expire |
| `walrus extend` instead of re-upload | Avoids the write fee and re-encoding | The blob needs to live longer |
| Storage pool (preview) | Each store pays only the write fee | Rust SDK / Move only; continuous write-and-delete against a stable footprint, one shared expiry |
| Deletable blobs (default) | Storage resources can be recovered | Unless permanence is required |

No new storage is bought when you store with `--permanent` and identical content is already certified as permanent with enough lifetime, or when your wallet already owns a certified blob of the same kind (deletable or permanent) for that content with enough lifetime. The CLI then returns `alreadyCertified`, which is expected and saves money. A default (deletable) store of content that is already certified elsewhere still registers a new blob and pays for storage, but skips re-uploading slivers.

## Related skills

- `walrus-blob-lifecycle`: extend, delete, and storage pools.
- `walrus-cli`: store, info, and dry-run commands.
- `walrus-ts-sdk`: programmatic cost estimation.
