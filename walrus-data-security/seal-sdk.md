# Seal SDK Integration Guide

Source: https://seal-docs.wal.app/ and https://www.npmjs.com/package/@mysten/seal

This reference file covers the practical details of integrating the Seal TypeScript SDK with Walrus for encrypted blob storage. For the conceptual overview of Walrus data security, see the parent SKILL.md.

## Overview

Seal provides threshold encryption with onchain access control. The workflow is:
1. Define an access policy as a Move smart contract on Sui
2. Encrypt data client-side using the Seal SDK (threshold encryption)
3. Store the ciphertext on Walrus (it is safe because it is encrypted)
4. To decrypt, the requesting user proves they meet the access policy; Seal key servers provide decryption shares

No single key server holds the full decryption key. A threshold of key servers must participate.

## Installation

```bash
npm install @mysten/seal @mysten/sui
```

## Client initialization

```typescript
import { SealClient } from '@mysten/seal';
import { SuiGrpcClient } from '@mysten/sui/grpc';

const suiClient = new SuiGrpcClient({
  network: 'testnet',
  baseUrl: 'https://fullnode.testnet.sui.io:443',
});

const sealClient = new SealClient({
  suiClient,
  // Required: one entry per key server. Key servers are network-specific.
  serverConfigs: [
    { objectId: '0x73d05d62c18d9374e3ea529e8e0ed6161da1a141a94d3f76ae3fe4e99356db75', weight: 1 }, // mysten-testnet-1
  ],
  verifyKeyServers: false,
});
```

## Key server object IDs

Seal requires key server object IDs for the target network. These identify the on-chain key server registry that coordinates threshold decryption.

**Important:** Key server object IDs are different for testnet and mainnet. Check the [Seal documentation](https://seal-docs.wal.app/) for the current values. Do not hardcode them — they may change with upgrades.

If you are building a frontend, these are commonly set as environment variables:
```
NEXT_PUBLIC_SEAL_PACKAGE_ID=<seal-package-id>
```

## Encryption flow

```typescript
import { fromHex, toHex } from '@mysten/sui/utils';

// 1. Choose the key ID: the policy object's ID, then a nonce so each blob gets its own key.
//    The `seal_approve` example below checks this prefix.
const nonce = crypto.getRandomValues(new Uint8Array(5));
const id = toHex(new Uint8Array([...fromHex(allowlistId), ...nonce]));

// 2. Encrypt the data
const { encryptedObject } = await sealClient.encrypt({
  threshold: 1,          // at most the total weight in serverConfigs
  packageId,             // the package that defines seal_approve
  id,                    // hex, without the package ID
  data: plaintextBytes,  // Uint8Array
});

// 3. Store the encrypted data on Walrus
const { blobId } = await walrusClient.walrus.writeBlob({
  blob: encryptedObject, // Uint8Array
  epochs: 30,
  deletable: false,
  signer: keypair,       // pays SUI for gas and WAL for storage
});
```

`encrypt` also returns `key`, the symmetric key. Anyone who has it can decrypt this blob without the policy, so discard it unless the user needs a backup.

## Decryption flow

```typescript
import { EncryptedObject, SessionKey } from '@mysten/seal';
import { Transaction } from '@mysten/sui/transactions';
import { fromHex } from '@mysten/sui/utils';

// 1. Read the encrypted blob from Walrus
const encryptedObject = await walrusClient.walrus.readBlob({ blobId: '<BLOB_ID>' });

// 2. Create a session key. The user signs one message per package and TTL.
const sessionKey = await SessionKey.create({
  address: userAddress,  // seal_approve sees this address as the sender
  packageId,
  ttlMin: 10,
  suiClient,
});
const { signature } = await keypair.signPersonalMessage(sessionKey.getPersonalMessage()); // or the user's wallet
await sessionKey.setPersonalMessageSignature(signature);

// 3. Build the policy check. It may only call seal_approve* functions in one package.
const { id } = EncryptedObject.parse(encryptedObject);
const tx = new Transaction();
tx.moveCall({
  target: `${packageId}::access::seal_approve`,
  arguments: [tx.pure.vector('u8', fromHex(id)), tx.object(allowlistId)],
});
const txBytes = await tx.build({ client: suiClient, onlyTransactionKind: true });

// 4. Decrypt
const plaintextBytes = await sealClient.decrypt({ data: encryptedObject, sessionKey, txBytes });
```

`tx.setSender` isn't needed: `onlyTransactionKind` leaves the sender out, and key servers run the check as the session key's address.

## The `seal_approve` Move function

Access policies are implemented as Move modules that define a `seal_approve*` function. Key servers dry-run it and return a key only if it doesn't abort. The key ID must be its first parameter.

Example: allowlist-based access control:
```move
module my_policy::access;

const ENoAccess: u64 = 0;

public struct Allowlist has key {
    id: UID,
    members: vector<address>,
}

entry fun seal_approve(id: vector<u8>, allowlist: &Allowlist, ctx: &TxContext) {
    // The key ID must start with this allowlist's object ID
    let prefix = object::id(allowlist).to_bytes();
    assert!(prefix.length() <= id.length(), ENoAccess);
    prefix.length().do!(|i| assert!(prefix[i] == id[i], ENoAccess));

    // The sender must be on the allowlist
    assert!(allowlist.members.contains(&ctx.sender()), ENoAccess);
}
```

**Always check that `id` belongs to the policy object.** The caller chooses both arguments. Without the prefix check, a member of any `Allowlist` from this package can pass their own allowlist with someone else's `id` and get that key.

The example leaves out creating and sharing the `Allowlist` and changing its members, which only an admin should be able to do. For a complete, versioned policy, see Seal's [`whitelist.move`](https://github.com/MystenLabs/seal/blob/main/move/patterns/sources/whitelist.move).

## Access control patterns

| Pattern | Description |
|---------|------------|
| **Allowlist** | Only specific addresses can decrypt. Managed via a shared Sui object. |
| **Token gate** | Only holders of a specific NFT or coin can decrypt. |
| **Time lock** | Data becomes decryptable after a specific epoch or timestamp. |
| **Subscription** | Decryption tied to an active subscription NFT. Access follows token transfers. |
| **Role-based** | Capabilities or role objects control access. |

## Session signing

Fetching decryption keys does not prompt the wallet once per key server. The app creates a `SessionKey` for the package with a TTL (for example, `ttlMin: 10`). The user signs its personal message once (`sessionKey.getPersonalMessage()`, then `sessionKey.setPersonalMessageSignature(signature)`). Until the TTL expires, the session key can retrieve multiple decryption keys for that package without further confirmation. See [Using Seal](https://seal-docs.wal.app/UsingSeal).

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `NoAccessError` | The key server's dry run of your `seal_approve` PTB aborted or did not succeed, so the policy denied this requester | Check that the policy allows the session key's address and that the PTB arguments (ID, policy object) are correct |
| `InvalidPTBError` | The PTB is not only `seal_approve*` Move calls in one package, with a non-empty ID as the first argument | Build the PTB from `seal_approve*` calls only, with `tx.build({ client, onlyTransactionKind: true })` |
| `ExpiredSessionKeyError` | The session key has expired (checked by the SDK, and by the key server as `InvalidCertificate`), or the key server rejected its TTL or creation time, for example because of clock skew | Create a new `SessionKey` and have the user sign its personal message again |
| `InvalidParameterError` | The PTB references an object the full node has not seen yet, for example a newly created one | Retry after the object is available on the full node |
| `InvalidThresholdError` | `threshold` is greater than the total weight of `serverConfigs` | Lower the threshold or add key servers |
| Majority key-server error (for example `NoAccessError`) | When too many key servers fail for the threshold to be reached, `fetchKeys` throws the most common error among their responses | Fix the underlying error. If servers were unavailable, check key server status and retry |
| `DecryptionError` | Symmetric decryption failed (AES-GCM failure or HMAC mismatch) | Check that you are decrypting the complete, unmodified ciphertext bytes |

## Limitations

- **Not for highly sensitive data.** Seal should not be used for a user's wallet keys, regulated personal data like PHI (personal health information), or local, state or federal government-level secret data. Seal's docs list this as a non-goal: capabilities for such use cases do not exist yet.
- **Key servers must be online for decryption.** If fewer than the threshold number of key servers are available, decryption fails.
- **Ciphertext is still public on Walrus.** The encrypted blob is visible to anyone. Security relies entirely on the encryption, not on obscurity.
- **Self-hosting key servers is possible but complex.** The Docker image is at `ghcr.io/mystenlabs/seal/key-server`. Check the Seal docs for setup instructions.
