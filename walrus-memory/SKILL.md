---
name: walrus-memory
description: >
  Gives AI agents persistent, portable, encrypted memory with Walrus Memory
  (MemWal): Seal-encrypted memories stored on Walrus, with access control on
  Sui. Use when the user asks about MemWal, Walrus Memory, agent memory across
  sessions or apps, or memory spaces and namespaces. Also use when the user is
  integrating the @mysten-incubation/memwal TypeScript SDK or the Python memwal
  SDK, or calling remember, recall, analyze, ask or restore. It also covers
  setting up the memwal-mcp server for Cursor, Claude Desktop, Claude Code or
  Codex, creating accounts and delegate keys, self-hosting the relayer, and the
  withMemWal middleware (Vercel AI SDK, LangChain, OpenAI SDK).
---

# Walrus Memory

Sources: [docs.wal.app/walrus-memory](https://docs.wal.app/walrus-memory) and [MystenLabs/MemWal](https://github.com/MystenLabs/MemWal). Extend this skill only from these sources.

Walrus Memory gives AI agents persistent, portable memory. It works like this:
- The **relayer** (a backend service) does the work. It embeds each memory, encrypts it with **Seal**, stores it as a blob on **Walrus**, and indexes it in pgvector for semantic search.
- In the manual flow (`MemWalManual`), the client encrypts instead, so the relayer never sees plaintext.
- A Move contract on **Sui** (`memwal::account`) enforces who can read and write.

Detailed references:
- `ts-sdk.md`: TypeScript API, account management, `withMemWal`.
- `python-sdk.md`: Python API, LangChain and OpenAI middleware.
- `mcp.md`: MCP clients, the eight tools, Streamable HTTP.

Related skills: `walrus-overview`, `walrus-data-security` (Seal), `sui-move`, `walrus-troubleshooting`.

## Concepts

- **Memory space.** The isolated unit of storage. It is defined by `owner address + namespace + app ID (package ID)`.
  - One owner can have many namespaces (for example `personal`, `work`, `research`). Each namespace is a separate space.
  - Memories never mix across spaces, and `recall` searches only the memory space you specify.
  - If you omit the namespace, the memory goes to `"default"`.
- **Operations.**
  - `remember`: store a memory with an embedding. It is async and returns a job ID immediately.
  - `recall`: natural-language search, ranked by cosine distance.
  - `analyze`: an LLM extracts facts from text and stores each fact as its own memory.
  - `ask`: recall plus LLM reasoning. Available in the Python SDK and through `POST /api/ask`. The TypeScript SDK does not wrap it yet.
  - `restore`: rebuilds the index from Walrus.
- **Owner and delegates.**
  - The owner is the Sui wallet that created the account.
  - Delegates are Ed25519 keypairs the owner authorizes. They can store, recall and decrypt, but cannot manage keys or transfer ownership.
  - Max 20 delegate keys per account.
- **Forget and delete.**
  - `POST /api/forget` deletes a namespace's vector index rows. The Walrus blobs persist, so `restore` can re-index them.
  - For permanent blob deletion, deployments with the Security Delete API offer a wallet-authenticated flow that prepares sponsored Sui deletion transactions. See [Delete memories programmatically](https://docs.wal.app/walrus-memory/guides/delete-memories-programmatically) and [Delete old memories](https://docs.wal.app/walrus-memory/guides/delete-old-memories).
- **Components.**
  - SDK (TypeScript or Python): signs requests.
  - Relayer (Rust + TS sidecar): embedding, encryption, storage, search.
  - Sui contract: ownership, delegate keys, Seal access.
  - Indexer: syncs contract events to PostgreSQL.
  - Walrus: encrypted blobs. Walrus is the source of truth; the database is a cache.
  - PostgreSQL + pgvector: embeddings.
- **Integration path.**
  - Default: `MemWal`.
  - `MemWalManual` when the relayer must never see plaintext.
  - `withMemWal` for auto-recall and auto-save in the Vercel AI SDK.
  - The Python SDK mirrors the TypeScript API.
  - The MCP server gives coding agents memory with no custom code.
  - Self-host the relayer when you need full control of the trust boundary.

## Account setup

1. Open [memory.walrus.xyz](https://memory.walrus.xyz) (mainnet) or [staging.memory.walrus.xyz](https://staging.memory.walrus.xyz) (testnet).
2. Connect your Sui wallet and create an account (one per Sui address).
3. Generate a delegate key.
4. Pass the `key` (private key hex) and the `accountId` (Sui object ID) to the SDK.

## TypeScript

```bash
npm install @mysten-incubation/memwal
```
```ts
import { MemWal } from "@mysten-incubation/memwal";

const memwal = await MemWal.create({
  key: process.env.MEMWAL_KEY,
  accountId: process.env.MEMWAL_ACCOUNT_ID,
  serverUrl: "https://relayer.memory.walrus.xyz",
  namespace: "my-app",
});

await memwal.rememberAndWait("User prefers dark mode");
const results = await memwal.recall({ query: "UI preferences" });
```

`remember()` returns a job ID immediately while the upload runs in the background. Confirm storage with `waitForRememberJob()`, or use `rememberAndWait()` as shown above.

## Python

```bash
pip install memwal
```
```python
from memwal import MemWal, RecallParams

memwal = await MemWal.create(key="...", account_id="...", env="prod", namespace="my-app")
await memwal.remember_and_wait("User prefers dark mode")
results = await memwal.recall(RecallParams(query="UI preferences"))
await memwal.close()
```

- `MemWal` is the async client. `MemWalSync` is the sync client with the same API.
- Choose the network with `env` (`prod` or `staging`), or pass `server_url` instead.
- Always close the client when done.

## MCP (Claude Code)

```bash
npx -y @mysten-incubation/memwal-mcp login --prod
claude mcp add --scope user memwal -- npx -y @mysten-incubation/memwal-mcp
```

- Run `login` in a real terminal with a TTY, because it opens a browser. An IDE's embedded terminal will not work.
- Restart the client after adding the server.
- The server exposes eight tools, including `memwal_remember` and `memwal_recall`.
- For Cursor, Claude Desktop and Codex configs, see `mcp.md`.

## Endpoints and IDs

| Network | Relayer | Dashboard |
|---|---|---|
| Mainnet (prod) | `https://relayer.memory.walrus.xyz` | `https://memory.walrus.xyz` |
| Testnet (staging) | `https://relayer-staging.memory.walrus.xyz` | `https://staging.memory.walrus.xyz` |

| Network | Package ID | Registry ID |
|---|---|---|
| Mainnet | `0xcee7a6fd8de52ce645c38332bde23d4a30fd9426bc4681409733dd50958a24c6` | `0x0da982cefa26864ae834a8a0504b904233d49e20fcc17c373c8bed99c75a7edd` |
| Testnet | `0xcf6ad755a1cdff7217865c796778fabe5aa399cb0cf2eba986f4b582047229c6` | `0xe80f2feec1c139616a86c9f71210152e2a7ca552b20841f2e192f99f75864437` |

**Managed relayer limits**
- Per account: 60 points/minute and 500 points/hour.
- Per delegate key: 30 points/minute.
- Storage: 1 GB per account.

**Point costs**
- `remember/bulk`: 10
- `analyze`: 5
- `remember`: 5
- `restore` and `remember/manual`: 3
- `ask`: 2
- Everything else: 1

## Rules and gotchas

- Create the account ID and delegate key before using any SDK.
- Set a namespace explicitly, per product surface, environment or domain.
- Wait for the remember job before calling `recall`. Otherwise the memory will not appear in results.
- Match the relayer to the network. Mainnet accounts fail on the staging relayer, and testnet accounts fail on the mainnet relayer.
- Use `analyze`, not `remember`, to turn a paragraph into many separate facts.
- `restore()` processes `limit` blobs per call (default 10). Call it repeatedly for large spaces.
