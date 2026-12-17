---
name: walrus-ts-sdk
description: >
  Explains how to store and read Walrus blobs from TypeScript/JavaScript with the @mysten/walrus SDK.
  Covers client setup on a SuiGrpcClient, writeBlob/readBlob, the WalrusFile API
  (writeFiles/getFiles, quilts), and writeFilesFlow/writeBlobFlow for browser wallets and resumable
  uploads. Also covers upload relays and tips, WASM loading in Vite or Next.js, error retries, and
  verifying a blob is certified before depending on it. Use when the user asks how to set up the
  Walrus TS SDK, store or upload a blob or file on testnet/mainnet, or hits "Too many failures while
  writing blob" in a React/browser app. Also use when a Vite build cannot load the Walrus WASM module,
  when the user wants to confirm a blob is actually stored, or when they mention storeBlob. For the
  CLI use `walrus-cli`; for REST use `walrus-http-api`.
---

# Walrus TypeScript SDK

`@mysten/walrus` talks to Walrus storage nodes directly or through an upload relay. Without a relay, a write is about 2,200 requests and a read about 335. All blobs are public, so encrypt anything confidential first (see `walrus-data-security`). If you are unsure about an API, check https://sdk.mystenlabs.com/walrus or the [WalrusClient TypeDocs](https://sdk.mystenlabs.com/typedoc/classes/_mysten_walrus.WalrusClient.html).

Related skills: `walrus-cli`, `walrus-http-api`, `walrus-data-security`, `walrus-blob-lifecycle` (extend, delete, full availability check), `walrus-quilts`, `walrus-move-integration`.

## Setup and storing a blob

```bash
npm install --save @mysten/walrus @mysten/sui
```

```typescript
import { SuiGrpcClient } from '@mysten/sui/grpc';
import { walrus } from '@mysten/walrus';

const client = new SuiGrpcClient({
  network: 'testnet',
  baseUrl: 'https://fullnode.testnet.sui.io:443',
}).$extend(walrus());

const { blobId, blobObject } = await client.walrus.writeBlob({
  blob: new TextEncoder().encode('Hello from the TS SDK!!!\n'), // Uint8Array only
  deletable: false,
  epochs: 3,
  signer: keypair, // needs SUI for gas and WAL for storage + write fee
});

const data = await client.walrus.readBlob({ blobId }); // Uint8Array; reads need no signer
```

- Always extend a `SuiGrpcClient`. Do not use the deprecated JSON-RPC `SuiClient`.
- There is no `storeBlob` method. Use `writeBlob` for raw bytes and `writeFiles` for files.
- The SDK bundles the system object IDs for each network. Pass `packageConfig: { systemObjectId, stakingPoolId }` only when targeting a custom deployment.
- The SDK docs recommend publishers and aggregators for many applications. Use the SDK when your app must interact with Walrus directly or users pay for their own storage, and prefer an upload relay over direct node writes.
- `blobId` (URL-safe base64) is what you read with. `blobObject.id` (`0x...`) is the Sui object used for lifecycle operations and verification.

## WalrusFile API (files and quilts)

All files passed to one `writeFiles` call go into a single quilt. Batch files into one call instead of writing one file per call.

```typescript
import { WalrusFile } from '@mysten/walrus';

const results = await client.walrus.writeFiles({
  files: [
    WalrusFile.from({ contents: new Uint8Array([1, 2, 3]), identifier: 'file1.bin' }),
    WalrusFile.from({ contents: new TextEncoder().encode('hello'), identifier: 'README.md', tags: { 'content-type': 'text/plain' } }),
  ],
  epochs: 3,
  deletable: true,
  signer: keypair,
}); // { id, blobId, blobObject }[]

const [file] = await client.walrus.getFiles({ ids: [blobOrQuiltId] });
await file.bytes(); await file.text(); await file.json();
await file.getIdentifier(); await file.getTags();

const blob = await client.walrus.getBlob({ blobId });
const [readme] = await blob.files({ identifiers: ['README.md'] });
const textFiles = await blob.files({ tags: [{ 'content-type': 'text/plain' }] }); // blob.files() lists every file in the quilt
```

`WalrusFile.from` accepts a `Uint8Array` or `Blob`, not a string. Convert text or JSON with `new TextEncoder().encode(JSON.stringify(obj))`.

## Browser uploads: use an upload relay

The error "Too many failures while writing blob" in a browser usually means a browser cannot open enough connections to send slivers to every shard. An upload relay receives the blob and distributes the slivers to the storage nodes for you. The client still signs and pays on Sui.

```typescript
const client = new SuiGrpcClient({ network: 'testnet', baseUrl: 'https://fullnode.testnet.sui.io:443' }).$extend(
  walrus({
    uploadRelay: {
      host: 'https://upload-relay.testnet.walrus.space', // mainnet: https://upload-relay.mainnet.walrus.space
      sendTip: { max: 1_000 }, // max tip in MIST; the client reads the required tip itself
    },
  }),
);
```

- The relay publishes its tip at `<host>/v1/tip-config`.
- If you see `Tip amount (…) exceeds the maximum allowed tip (…)`, raise `max`.
- To set the tip manually instead, use `sendTip: { address, kind: { const: 105 } }` or `kind: { linear: { base: 105, perEncodedKib: 10 } }`.

## Browser wallets and resumable uploads: flows

Browsers block a wallet popup that is not opened directly by a user action. Signing register and certify from a single click therefore gets the second popup blocked. Give each transaction its own button:

```typescript
const flow = client.walrus.writeFilesFlow({ files: [WalrusFile.from({ contents: new Uint8Array(fileData), identifier: 'my-file.txt' })] });
await flow.encode();

async function handleRegister() { // button 1
  const result = await signAndExecuteTransaction({ transaction: flow.register({ epochs: 3, owner: currentAccount.address, deletable: true }) });
  if (result.$kind === 'FailedTransaction') throw new Error(result.FailedTransaction.status.error?.message);
  await flow.upload({ digest: result.Transaction.digest });
}
async function handleCertify() { // button 2
  const result = await signAndExecuteTransaction({ transaction: flow.certify() });
  if (result.$kind === 'FailedTransaction') throw new Error(result.FailedTransaction.status.error?.message);
  const files = await flow.listFiles();
}
```

For crash recovery, persist every step and pass the saved step back as `resume`. Completed steps are skipped and only missing slivers are uploaded:

```typescript
const flow = client.walrus.writeBlobFlow({ blob });
for await (const step of flow.run({ signer, epochs: 3, deletable: true })) await db.save(id, step);
const resumed = client.walrus.writeBlobFlow({ blob, resume: await db.load(id) });
```

Both flows also provide `executeRegister({ signer, epochs, deletable, owner })` and `executeCertify({ signer })`, which sign and return typed step results. `writeBlob` and `writeFiles` also accept `onStep` and `resume`.

## WASM loading (Vite, Next.js)

The SDK needs WASM bindings to encode and decode blobs. When the bundler cannot locate the binary, pass `wasmUrl`. Do not try `optimizeDeps.exclude`; it is not the documented fix.

```typescript
import walrusWasmUrl from '@mysten/walrus-wasm/web/walrus_wasm_bg.wasm?url';
const client = new SuiGrpcClient({ network: 'testnet', baseUrl: 'https://fullnode.testnet.sui.io:443' })
  .$extend(walrus({ wasmUrl: walrusWasmUrl }));
// or a CDN / self-hosted copy:
walrus({ wasmUrl: 'https://unpkg.com/@mysten/walrus-wasm@latest/web/walrus_wasm_bg.wasm' });
```

For Next.js API routes, add `serverExternalPackages: ['@mysten/walrus', '@mysten/walrus-wasm']` to `next.config`. Turbopack shows a missing setting as a `/ROOT/...` path. If you cannot use that setting, fall back to `wasmUrl`.

## Verify before depending on a blob

A write result does not prove the blob is durably stored. Read the `Blob` object back by its object ID:

```typescript
const blob = await client.walrus.getBlobObject(blobObject.id);
const durable =
  blob.certified_epoch != null &&          // null until certified
  currentEpoch < blob.storage.end_epoch && // current epoch from system state or `walrus info`
  !blob.deletable;                         // a deletable blob can vanish before end_epoch
if (!durable) throw new Error('Blob is not durably available yet');
```

The object's `blob_id` field is a `u256`, not the base64 ID used in aggregator URLs. Do not splice it into a URL. For the full integrity check, see `walrus-blob-lifecycle`.

## Errors

- `RetryableWalrusClientError` (`import { RetryableWalrusClientError } from '@mysten/walrus'`) comes from stale data after an epoch change. On `error instanceof RetryableWalrusClientError`, call `client.walrus.reset()` and then retry. A retry is not guaranteed to succeed.
- To see the node errors that `readBlob` absorbs, pass `storageNodeClientOptions: { onError: (e) => console.log(e) }`.
- Node's 10-second `connectTimeout` can be too short for slow nodes. Pass a custom `fetch` (for example undici `Agent({ connectTimeout })`) in `storageNodeClientOptions`.
