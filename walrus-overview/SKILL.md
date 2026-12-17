---
name: walrus-overview
description: >
  Explains what Walrus is, how it stores and reads data, and which Walrus tool to use.
  Use when the user is new to Walrus, asks "what is Walrus", "how does Walrus work",
  "what is a blob", or "blob ID vs object ID". Also use when choosing between the CLI,
  HTTP API (publisher/aggregator), TypeScript SDK, upload relay, or Move integration,
  for example when storing files from a web app or browser. Covers architecture
  (clients, storage nodes, Sui), erasure coding, Point of Availability, and comparisons
  with AWS S3 or IPFS. This is the entry point for Walrus newcomers.
---

# Walrus Overview

## Quick start

Walrus is a **decentralized blob storage protocol built on Sui**. Clients encode files with **RedStuff erasure coding** into slivers spread across shards on independent storage nodes. Sui coordinates payments (WAL for storage, SUI for gas), registration and certification. **All blobs are public by default.**

Default tool for apps: use the **TypeScript SDK** (`@mysten/walrus`), and in the browser upload through the **upload relay**. Mainnet has no public publisher.

## Task: explain what Walrus is and how it works

A good answer covers each of these points:
- [ ] It is a decentralized storage protocol built on Sui, where Sui is the coordination layer and not the data layer.
- [ ] It has three actors:
  - **Clients** (CLI, SDK, HTTP) encode, distribute and register blobs.
  - **Storage nodes**, run by independent operators, hold slivers on shards and sign receipts.
  - **The Sui blockchain** manages payments, storage resources, shard assignment and blob certification.
- [ ] Storing works in these steps:
  1. The client encodes the blob with RedStuff into slivers across all shards (about 4.5x overhead).
  2. The client registers the blob on Sui.
  3. Slivers are sent to the nodes, and each node returns a signed receipt.
  4. Once 2/3 of the nodes have signed, the signatures form an availability certificate that is posted on Sui.
  5. That posting is the **Point of Availability (PoA)**. From then on, the blob is guaranteed available for its full duration.
- [ ] Reading works by collecting slivers from more than 1/3 of nodes and reconstructing the blob, or by letting an aggregator serve it over HTTP.
- [ ] The key properties are:
  - Public by default, so encrypt first if the data must be private.
  - Content-addressed.
  - Tolerates up to 1/3 of shards being controlled by faulty or malicious storage nodes, as long as honest nodes manage more than 2/3.
  - Storage lasts at most 53 epochs. An epoch is 14 days on Mainnet (1 day on Testnet), so the Mainnet maximum is about 2 years, and blobs must be renewed to last longer.
  - A blob can be at most about 13.6 GiB.

When comparing with S3: Walrus has no single controlling operator, provides cryptographic verification, is public rather than private by default, stores flat blobs with no directories, and charges per epoch in WAL and SUI. It replaces only the object-storage part of a cloud stack.

## Task: blob ID vs Sui object ID

| | Blob ID | Sui object ID |
|---|---------|---------------|
| Format | URL-safe base64 (`M4hsZGQ1oCk...`) | `0x...` hex, the on-chain `Blob` object |
| Derived from | Blob content (content-addressed) | The Sui transaction |
| Same content uploaded twice | **Same** blob ID | Each new registration gets its own object ID. A store creates no new object only when your wallet already owns a certified blob of the same kind for that content (reused, or extended if too short), or when you store with `--permanent` and the content is already certified as permanent with enough lifetime. |
| Used for | Reading | Lifecycle operations: extend, delete, share, burn |
| Store response field | `blobId` | `blobObject.id` |

## Task: choose a tool (CLI, HTTP API, TypeScript SDK, Move)

| Situation | Use |
|-----------|-----|
| Web app or JS/TS code | TypeScript SDK (`walrus-ts-sdk`) |
| Browser upload | SDK + **upload relay**, because a browser cannot open connections to every storage node to distribute slivers itself (the relay may charge a tip) |
| Server with a funded wallet | TypeScript SDK, which writes to storage nodes directly |
| Users hold no SUI or WAL | Your own authenticated publisher, or the SDK with a backend signer (`walrus-http-api`). An upload relay never pays: the client still registers, certifies and pays on Sui, so a relay fits callers that hold a wallet, or wallet-less users only when your app signs and funds for them. |
| Reads only | Aggregator. Many free public aggregators exist on both networks. |
| Terminal or CI | `walrus store` or `walrus json` (`walrus-cli`) |
| Any language over HTTP | Publisher/aggregator REST API (`walrus-http-api`) |
| Move contracts | Walrus Move dependency (`walrus-move-integration`) |

**Publisher rule:** Walrus runs no public unauthenticated publisher on Mainnet and has no plans to. Server-side HTTP uploads therefore mean running your own publisher behind authentication. Never point an app at a "public Mainnet publisher". Public publishers exist only on Testnet.

### Example answer

User: "I want to store files on Walrus from my web app. Should I use the CLI, HTTP API, or TypeScript SDK?"

> Use the TypeScript SDK (`@mysten/walrus`). For uploads from the browser, route them through an upload relay. A browser can't open connections to every storage node to distribute the encoded slivers itself, so the relay does that for it. If you would rather upload server-side over HTTP, note that Mainnet has no public publisher: you'd need to run your own publisher behind authentication. Reads can go through any public aggregator. The CLI is for terminal or CI use, not web apps.

## Reference: other terms

- **Deletable blob** (the default) can be removed by its owner before expiry. A **permanent** blob cannot be deleted before expiry, even by the uploader.
- **Shared blob:** a `Blob` in a Sui shared object that anyone can fund and extend. `SharedBlob` is the reference wrapper, and custom wrappers are also possible.
- **Quilt:** one storage unit that holds many small blobs.
- **Storage pool** (preview): one pre-paid reservation shared by many blobs. Each store pays only the write fee, and all blobs in the pool expire together. It is available only in the Rust SDK and Move.

## Go deeper

| Topic | Skill |
|-------|-------|
| Costs and estimation | `walrus-storage-costs` |
| Extend, delete, share, status (`walrus blob-status` / `getBlobObject`) | `walrus-blob-lifecycle` |
| Many small files | `walrus-quilts` |
| Static sites (`site-builder`) | `walrus-sites` |
| Encryption (for example Seal) | `walrus-data-security` |
| Errors | `walrus-troubleshooting` |
| Persistent memory for AI agents (Walrus Memory / MemWal) | `walrus-memory` |
