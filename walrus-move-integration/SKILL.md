---
name: walrus-move-integration
description: >
  Explains how Sui Move contracts reference, wrap, and manage Walrus Blob objects. Use when
  the user asks how to wrap a Walrus Blob in a custom Move struct, set up Move.toml with the
  Walrus package dependency (mainnet/testnet subdir), read Blob fields such as blob_id, size,
  certified_epoch or end_epoch, check whether a blob is still live, extend or delete a blob
  via walrus::system, burn a blob, share a blob with walrus::shared_blob, or debug
  VMVerificationOrDeserializationError / EWrongVersion. Also use for wrapped_blob.move or the
  Walrus Move package.
---

# Walrus Move Integration

## Quick start

`walrus::blob::Blob` is `public struct Blob has key, store`. Because it has **`store`**, it can be a field of your own object and can be transferred from your package. It holds metadata only; **Move cannot read blob content**.

1. Add the dependency in Move.toml. See "Set up Move.toml" below.
2. Wrap the blob:

```move
module my_app::wrapped_blob;

use walrus::blob::Blob;

public struct WrappedBlob has key {
    id: UID,      // the wrapper's own UID; the blob keeps its own
    blob: Blob,
}

public fun wrap(blob: Blob, ctx: &mut TxContext): WrappedBlob {
    WrappedBlob { id: object::new(ctx), blob }
}
```

3. Build and publish:

```sh
sui move build
sui move test
sui client publish --skip-dependency-verification
```

## Set up Move.toml

Use `edition = "2024"`, never `2024.beta`. Add the Walrus git dependency with the `subdir` for your network. Do **not** add a `Sui = { git = ... }` dependency or an `[addresses]` section, because the 2024 edition resolves the framework automatically.

Testnet example:

```toml
[package]
name = "my_walrus_app"
edition = "2024"

[dependencies]
Walrus = { git = "https://github.com/MystenLabs/walrus.git", rev = "main", subdir = "testnet-contracts/walrus" }
```

Choose `subdir` by network:
- Testnet: `testnet-contracts/walrus`.
- Mainnet: `mainnet-contracts/walrus`.
- Development: `contracts/walrus`.

Pin `rev` to a commit for production.

Never hardcode package IDs. Look them up in the [Network Reference](https://docs.wal.app/docs/network-reference#package-ids). For Testnet, the latest version is also at the bottom of `testnet-contracts/walrus/Move.lock`.

Setup checklist:
- [ ] `edition = "2024"`
- [ ] Walrus git dependency with the correct network `subdir`
- [ ] No explicit Sui dependency and no `[addresses]` section
- [ ] `rev` pinned to a commit
- [ ] Package IDs taken from the Network Reference or Move.lock
- [ ] `sui move build` succeeds

## Wrap a Blob

Use the quick-start code. The wrapper needs `key` and `id: UID` created with `object::new(ctx)`, plus a `blob: Blob` field. After wrapping, only your module's functions can reach the blob, so you control who manages it and where it is transferred.

## Check whether a blob is live

Use these `walrus::blob` accessors together with the shared `System` object:
- `certified_epoch(blob)` returns `&Option<u32>`. It stays `none` until Walrus certifies the blob.
- `end_epoch(blob)` returns `u32`, the storage end epoch, which is exclusive.
- `system.epoch()` returns the current Walrus epoch.

A blob is live when `certified_epoch` is `some` and `system.epoch()` is less than `end_epoch`.

This check covers the blob's on-chain status only. Reading the data requires the CLI, SDK, or HTTP API.

Other accessors are `object_id`, `blob_id` (`u256`), `size`, `encoding_type`, `registered_epoch`, `storage`, `is_deletable` and `encoded_size`. See the `walrus::blob` source in https://github.com/MystenLabs/walrus/tree/main/contracts/walrus.

## Extend, delete, or burn a blob

Extending and deleting go through `walrus::system` and take the shared `System` object.

| Call | Effect |
|---|---|
| `system::extend_blob(system, blob, extended_epochs, payment)` | Extends storage by `extended_epochs` and pays from a `Coin<WAL>` |
| `system::extend_blob_with_resource(system, blob, extension)` | Extends using a `Storage` resource you already own, which must match the blob's size and last longer |
| `system::delete_blob(system, blob)` | Consumes a **deletable** blob and returns its `Storage` resource for reuse |
| `blob::burn(blob)` | Destroys the `Blob` object only; the data stays on Walrus and storage is **not** refunded |

Metadata functions on `walrus::blob`: `insert_or_update_metadata_pair`, `remove_metadata_pair`, `add_metadata`, `take_metadata`.

## Share a blob

`walrus::shared_blob` wraps a blob in a shared `SharedBlob` that works as a tip jar: anyone can add WAL, and anyone can spend the stored funds to extend the blob.

- `new(blob, ctx)` shares the blob with no funds.
- `new_funded(blob, funds, ctx)` shares it with an initial balance.
- `fund(shared_blob, coin)` adds WAL.
- `extend(shared_blob, system, extended_epochs, ctx)` extends the blob from the stored funds.

The CLI equivalent is `walrus share --blob-obj-id <SUI_OBJ_ID>`.

Storage pools (preview) are also exposed on `walrus::system`. For those, see https://docs.wal.app/docs/system-overview/storage-pools.

## Debug `VMVerificationOrDeserializationError`

This error means you built against contracts that do not match the deployed package. Work through these fixes in order and rebuild after each one:

1. Fix the `subdir` so it matches the network.
2. Set `rev` to a revision compatible with the deployed package.
3. Remove the stale `Move.lock`: `rm Move.lock && sui move build`.
4. If you get `EWrongVersion` (abort code 1) from `system::inner_mut`, you are calling through an old package ID after an upgrade. Switch to the current ID from the Network Reference.
