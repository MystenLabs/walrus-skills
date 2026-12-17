---
name: walrus-http-api
description: >
  Stores and reads Walrus blobs over the publisher/aggregator REST API with plain HTTP
  (curl PUT/GET, any language, no SDK). Use when the user asks how to upload or store a
  file on Walrus with curl, download or read a blob by blob ID or object ID, which publisher
  or aggregator URL to use on mainnet or testnet, how to set epochs, deletable, permanent,
  send_object_to or reuse_resources, how to parse newlyCreated/alreadyCertified responses,
  how to let walletless users upload (sponsored uploads, backend publisher, upload relay),
  byte-range or video streaming from an aggregator, or when troubleshooting HTTP errors
  (404 after upload, 413, 503) and CDN caching. For quilt HTTP endpoints use `walrus-quilts`;
  for the `walrus` binary use `walrus-cli`.
---

# Walrus HTTP API

Publishers store blobs (HTTP PUT). Aggregators read blobs (HTTP GET). These are separate services with different URLs. Docs: https://docs.wal.app/docs/http-api/storing-blobs and https://docs.wal.app/docs/http-api/reading-blobs. Fetch the relevant page if you are unsure about an endpoint.

Related skills: `walrus-quilts` (batched blobs), `walrus-cli`, `walrus-ts-sdk`, `walrus-blob-lifecycle` (extend/delete/share), `walrus-data-security` (encryption).

## Store (publisher)

```sh
# String data
curl -X PUT "$PUBLISHER/v1/blobs?epochs=5" -d "some string"
# File
curl -X PUT "$PUBLISHER/v1/blobs?epochs=5" --upload-file "some/file"
```

**There is no public unauthenticated publisher on Mainnet.** On Mainnet, use one of these instead:
- run your own authenticated publisher,
- use the upload relay `https://upload-relay.mainnet.walrus.space` through the TypeScript SDK (`uploadRelay` option) or another client with a funded signer. The relay is not a publisher: it accepts bytes at `/v1/blob-upload-relay`, not `PUT /v1/blobs`, and the client still registers and certifies the blob onchain and pays WAL and SUI, plus a tip if one is configured,
- use the TypeScript SDK, or
- use the CLI.

Public publishers exist only on Testnet: `https://publisher.walrus-testnet.walrus.space`.

| Parameter | Effect | Default |
|---|---|---|
| `epochs` | Storage epochs. Always set it explicitly. | 1 |
| `deletable=true` | Deprecated since 1.35. Blobs are deletable by default. The flag does nothing, except that combining it with `permanent=true` returns 400. | No-op |
| `permanent=true` | The blob cannot be deleted before expiry | Must be explicit |
| `send_object_to=<address>` | Sends the resulting `Blob` Sui object to another address | Publisher's wallet |
| `reuse_resources=true` | Reuses storage or blob objects the publisher wallet already owns | `false`. Keep it off when concurrent stores share one wallet. |

A store response has one of two shapes, and both mean success:
- `newlyCreated` contains `blobObject.blobId`, `blobObject.id` (the Sui object ID), `blobObject.storage.endEpoch`, `resourceOperation`, and `cost`.
- `alreadyCertified` contains `blobId` and `endEpoch`, plus either `event` (`txDigest` and `eventSeq`, which you can look up on Suiscan) or `object` (the blob object ID). A publisher returns it with `event` when you pass `permanent=true` and the content is already certified as permanent with sufficient lifetime, and with `object` when you pass `reuse_resources=true` and the publisher wallet already owns a certified deletable blob for that content with sufficient lifetime. With default parameters, a store always returns `newlyCreated`.

`storageSize` is about 66 MB even for a tiny blob, because each blob carries about 64 MB of fixed metadata overhead. Metadata cost dominates for blobs under about 10 MB. Use quilts for many small blobs.

## Read (aggregator)

```sh
curl "$AGGREGATOR/v1/blobs/<BLOB_ID>" -o output.file
curl "$AGGREGATOR/v1/blobs/by-object-id/<OBJECT_ID>" -o output.file
```

Public aggregators are available on both Mainnet and Testnet. They charge no fees, need no wallet, and set CORS headers, so browser reads work directly.
- Mainnet: `https://aggregator.walrus-mainnet.walrus.space`
- Testnet: `https://aggregator.walrus-testnet.walrus.space`
- Full list: https://docs.wal.app/operators.json

Reading by object ID returns these blob attributes as HTTP headers: `content-disposition`, `content-encoding`, `content-language`, `content-location`, `content-type`, `link`. Reading by blob ID returns no content type, and the aggregator blocks type sniffing.

Consistency checks: add `?strict_consistency_check=true` for strict checks, or `?skip_consistency_check=true` only when the writer is trusted.

Byte ranges: aggregators honor the `Range` header and return `206`. There is also a query-parameter form. A range read verifies only the bytes it fetches.
```sh
curl -H "Range: bytes=0-999" "$AGGREGATOR/v1/blobs/<BLOB_ID>"
curl "$AGGREGATOR/v1/blobs/<BLOB_ID>/byte-range?start=0&length=1024"
```

For `<video>` or `<audio>` sources, set the `content-type` attribute on the blob and use the by-object-id URL. Otherwise the browser downloads the file instead of playing it.

Aggregators have no info endpoint. Use `walrus info` for the current epoch, epoch duration, and system parameters. A daemon serves `/status` (returns `OK`) and its OpenAPI docs at `/v1/api`.

## Walletless / sponsored uploads

Walrus has no gas-sponsorship primitive. Sponsoring means your wallet pays for the store, and every store spends real WAL and SUI in 2 transactions: register (WAL and SUI) and certify (SUI). The default pattern is a backend publisher:
1. The client authenticates to your backend.
2. The backend applies policy (quotas, sizes, duration) and forwards the bytes to your own funded publisher.
3. The publisher stores the blob with `send_object_to=<user address>`, so the user owns the `Blob` object.
4. The backend returns the blob ID.

Alternatives:
- **Upload relay:** the client or app signs and pays, plus a tip if one is configured. Use it for browser and mobile clients.
- **Direct TypeScript SDK:** the backend holds the signer.

Pitfalls:
- **Never expose an unauthenticated publisher on Mainnet.** Anyone who reaches it spends your SUI and WAL. Put JWT auth or a gateway in front of it.
- **Don't sign many concurrent stores from one wallet.** The publisher uses sub-wallets to avoid this. If you build your own uploader, give each concurrent worker its own funded address.
- **Keep `reuse_resources` off** when a wallet is shared. Otherwise a blob can end up registered but never certified.
- **Keep the main wallet topped up** with both SUI and WAL. The publisher refills its sub-wallets from it.

## Troubleshooting

- **404 right after upload:** a CDN cached the 404 before the blob propagated. Retry with backoff.
- **`503 BLOB_UNAVAILABLE`:** the blob is temporarily unretrievable. This is retryable, so retry with backoff.
- **`413 Payload Too Large`:** the publisher's `--max-body-size` (in KiB) defaults to 10240 (10 MiB). Use the CLI, the TypeScript SDK, or your own publisher with a higher `--max-body-size`.
- **Outdated aggregator URLs:** `aggregator.walrus.site` and `aggregator.devnet.walrus.space` are old. Use the URLs listed above.
