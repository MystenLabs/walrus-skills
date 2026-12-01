---
name: walrus-data-security
description: >
  Explains Walrus data security guarantees and how to keep Walrus data private by
  encrypting it on the client with Seal (threshold encryption with onchain access
  control). Use when the user wants to store private, sensitive, personal or regulated
  data on Walrus, asks whether blobs are public, asks about blob ID secrecy, data
  residency, region or node placement, or wants to restrict who can read a blob
  (subscribers, allowlists, token-gated or time-locked content). Also use when the
  user is working with @mysten/seal, writing seal_approve Move policies, debugging
  Seal errors, or asking about Nautilus (TEE off-chain computation) with Walrus data.
---

# Walrus Data Security

## Sources and references

- Sources: https://docs.wal.app/docs/data-security, https://seal-docs.wal.app/ and https://www.npmjs.com/package/@mysten/seal. If you are unsure, fetch the relevant page before answering.
- Load `seal-sdk.md` for the following:
  - SealClient setup and key server object IDs
  - the encrypt and decrypt flow
  - the `seal_approve` Move function pattern
  - access patterns: allowlist, token gate and time lock
  - session signing and the Seal error table
- Load the uploading skills (`walrus-cli`, `walrus-ts-sdk`, `walrus-http-api`) when the user is ready to store the ciphertext.

## Core facts (state these plainly)

- **Every Walrus blob is public by default.** Anyone with a blob ID can fetch the blob, and blob IDs are not secrets. Blob IDs are derived deterministically from the content.
- **What Walrus provides.** Walrus provides **availability and integrity, not confidentiality**. It has no native encryption, no access control and no private or permissioned blob setting.
- **Encryption is the user's responsibility.** Encrypt on the client before upload, for example with Seal. Walrus stores and serves the ciphertext as-is, and the blob ID should still be treated as public.
- **No placement control.**
  - Walrus does not let you choose which storage nodes or geographic regions hold your data.
  - Each blob is erasure-coded into slivers that are distributed across all shards.
  - A Sui smart contract assigns shards to storage nodes.
  - Do not store personal or regulated data in the clear. Encrypt it, keep the plaintext and the keys off Walrus, and store only what you accept as permanently public.
- **Deletion is not privacy.** Copies can persist in caches, on past storage nodes or in user downloads. Encryption is the only reliable privacy mechanism.

## Availability and integrity guarantees

- **Writes.** Writes succeed, and the data stays available, while 2/3 of shards are run by honest nodes.
- **Reads.** After a write, reads work even if only 1/3 of nodes are available.
- **Point of availability (PoA).** PoA is observable as a Sui event. Before PoA the uploader is responsible for availability. After PoA, Walrus maintains the blob for the full storage period.
- **Integrity.** Encoding happens on the client, so it can be wrong, by mistake or on purpose. The default and strict consistency checks detect this.
- **Inconsistency proofs.** For an incorrectly encoded blob, storage nodes produce an inconsistency proof and reads return `None`. A correctly stored blob cannot receive a false inconsistency proof.

## Seal: gating who can decrypt

Seal is threshold encryption: no single party holds the full decryption key. The access policy lives on Sui as a Move `seal_approve` function. Typical policies:
- **Allowlist:** for example, the subscriber addresses.
- **Token gate:** for example, holders of a subscription NFT or token.
- **Time lock.**

The flow is:
1. Encrypt locally.
2. Store the ciphertext on Walrus.
3. Readers ask Seal key servers to decrypt, and the key servers check `seal_approve`.

The encrypted blob stays public on Walrus; only decryption is gated.

```bash
npm install @mysten/seal
```

```typescript
import { SealClient } from '@mysten/seal';
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';

const suiClient = new SuiClient({ url: getFullnodeUrl('mainnet') });
const sealClient = new SealClient({ suiClient, network: 'mainnet' });
```

Key server object IDs differ between testnet and mainnet. Take the current values from https://seal-docs.wal.app/.

## Common mistakes

- **Missing sender on the PTB.** Call `tx.setSender(address)` on the PTB before passing it to Seal, and make the sender match the address requesting decryption. If you skip this, decryption fails with `Transaction was not signed by the correct sender`. This is the most common Seal error.
- **`Connected wallet does not support Seal session signing`.** The user must approve each signature individually or switch to a wallet that supports sessions.
- **Treating Seal as Walrus-native encryption.** Seal is a separate system that works alongside Walrus.
- **Using Seal for HIPAA/PHI or government-classified data.** Seal's threshold-trust model among key servers might not meet those regulatory requirements.

## Nautilus

Nautilus runs sensitive or heavy computation in a self-managed TEE. It currently supports AWS Nitro Enclaves, and attestations are verified onchain by Move contracts. Uses include:
- oracles
- AI agents
- DePIN
- fraud prevention
- identity management

Getting started: https://docs.sui.io/concepts/cryptography/nautilus/using-nautilus
