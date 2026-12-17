---
name: walrus-sites-publishing
description: >
  Deploys, updates, and manages static websites on Walrus Sites with the
  site-builder CLI. Use when the user wants to deploy a built frontend (React,
  Vite, dist/) to Walrus Sites on testnet or mainnet, update a site after code
  changes, asks the difference between site-builder deploy, publish and update,
  chooses --epochs (e.g. "is --epochs 5 enough?"), sees a 404 on a Walrus Site
  (expired blobs or SPA routes like /dashboard), configures ws-resources.json
  routes, headers or redirects, checks expiry with site-builder sitemap, extends
  blob storage, sees site-builder errors, or destroys a site.
  For running a local portal to view testnet sites, see the `walrus-sites/portal` skill.
---

# Walrus Sites publishing

> **MCP tool:** When available in your environment, also query the Sui documentation MCP server (`https://sui.mcp.kapa.ai`) for up-to-date answers. Use it for verification and for details not covered by these reference files.

> **Source constraint:** All information sourced from [MystenLabs/walrus-sites](https://github.com/MystenLabs/walrus-sites) and [docs.wal.app](https://docs.wal.app/docs/sites). Do not use third-party blogs or unofficial tutorials.

## Setup

- Install: `suiup install site-builder` and `suiup install walrus` (the `walrus` CLI needs a config context for the target network).
- Download the config, which `suiup` does not create: `curl https://raw.githubusercontent.com/MystenLabs/walrus-sites/refs/heads/$NETWORK/sites-config.yaml -o ~/.config/walrus/sites-config.yaml` (`$NETWORK` is `testnet` or `mainnet`). site-builder searches the current directory, `$XDG_CONFIG_HOME/walrus/`, `~/.config/walrus/` and `~/.walrus/`, or takes `--config <PATH>`.
- The config's `contexts:` map holds, per network, the Walrus Sites framework `package`, the `staking_object`, and a `general:` block (`wallet_env`, `walrus_context`, optionally `walrus_package`, `rpc_url`, `wallet`, `walrus_binary`, `walrus_config`, `gas_budget`). Since site-builder v2.9.1 the Walrus package is resolved from the staking object, so `walrus_package` is optional.
- site-builder picks the network from the config context, not from `sui client active-env`. Both branches' files set `default_context: mainnet`, so for testnet pass `--context testnet` before the subcommand: `site-builder --context testnet deploy ...`. Your Sui `client.yaml` needs an env matching the context's `wallet_env`, or you get "Env 'testnet' not found".
- You need SUI for gas and WAL for storage. On testnet, get SUI from the Sui faucet, then exchange it 1:1 with `walrus get-wal` (default 0.5 SUI; `--amount` is in MIST). There is no separate WAL faucet.

## Deploy

```bash
npm run build                                     # always build first
echo '{}' > ws-resources.json                     # first deploy only
site-builder deploy --epochs max --ws-resources ./ws-resources.json dist/   # dist/, never src/
git add ws-resources.json && git commit -m "Track Walrus site object ID"
```

- `deploy` is the recommended command for every deploy. With no object ID it publishes a new site and writes its `object_id` to the `--ws-resources` path, or to `<DIR>/ws-resources.json` (inside the build output) when the flag is omitted. Later runs read that `object_id`, or take `--object-id <ID>`, and update the same site in place.
- Keep `ws-resources.json` in a tracked path outside the build output and pass `--ws-resources` on every deploy. The file must already exist when you pass the flag (`{}` is enough). Without the flag, the next build wipes the written ID and the next deploy creates a new site.
- The output gives the site object ID and a base36 URL for a local portal (`http://<b36>.localhost:3000`).
- Updates re-upload only changed resources, add new ones and remove deleted ones. A longer duration also extends the existing blobs, so redeploying is how you extend storage.

### Storage duration

One of `--epochs`, `--end-epoch <N>`, or `--earliest-expiry-time <RFC3339>` is required. Walrus caps storage at 53 epochs ahead, and `--epochs max` requests the cap.

- Testnet: an epoch is 1 day, so the cap is about 53 days. Use `--epochs 30` or higher, or `max`.
- Mainnet: an epoch is 14 days. Use `--epochs max` (about 2 years) and redeploy before expiry to extend.
- `--epochs 5` on testnet expires in 5 days, after which the site returns a 404.
- `--permanent` only makes blobs non-deletable. It does not extend storage beyond the chosen duration, and permanent blobs cannot be removed by `destroy`, so do not use it for production sites.

### Legacy `publish` and `update`

- `site-builder publish --epochs 30 dist/` always creates a **new** site object, which means a new object ID and a new URL.
- `site-builder update --epochs 30 dist/ <SITE_OBJECT_ID>` updates an existing site; the object ID is a required argument.
- Prefer `deploy`, which does either.

To add or replace individual files without redeploying the directory:

```bash
site-builder update-resources --site-object 0x<id> --epochs max --resources dist/new-file.html:/new-file.html
```

## `ws-resources.json`

The site-builder reads and writes this file; edits take effect only after another `site-builder deploy`.

```json
{
  "site_name": "My App",
  "object_id": "0x...",
  "routes": { "/*": "/index.html" },
  "headers": {
    "/assets/*": { "Cache-Control": "public, max-age=31536000, immutable" }
  },
  "redirects": {
    "/old-page": { "location": "/new-page", "status_code": 301 },
    "/legacy/**/*": { "location": "/index.html", "status_code": 302 }
  }
}
```

- **`routes`** map client-side paths to deployed resources. An SPA needs `"/*": "/index.html"`, or direct navigation to `/dashboard` returns 404 because the portal looks up the exact path as a resource. More specific patterns win over `/*`.
- **`headers`** keys are glob patterns matched against resource paths; when several match, the one with the most path segments wins. Common uses are `Content-Type` overrides, `Cache-Control`, `Content-Disposition`, and `Content-Encoding` for pre-compressed assets.
- **`redirects`** are real HTTP redirects. The portal checks them only when the requested path is not a deployed resource, and before `routes`. `*` matches one segment and `**/*` any number; `location` is a site path or a full URL.
- **`site_name`** is the on-chain display name only.

## 404 troubleshooting

**Whole site 404s and nothing changed:** the blobs probably expired. Do not suggest code changes. Check expiry:

```bash
site-builder sitemap 0x<site-object-id>
```

This lists every resource with its blob or quilt patch ID and earliest expiration date. An expired blob returns a distinct 404 that reads "This content is no longer available / It may have expired" and names the Blob ID; it bypasses redirects, routes, and the `404.html` fallback. Redeploy with `--epochs max` (or a higher value).

**Homepage works but `/dashboard` 404s:** SPA routing, not a deployment bug. Add the `routes` fallback above and run `site-builder deploy` again.

## Destroy

```bash
site-builder destroy 0x<site-object-id>
```

Deletes the site's deletable blobs from Walrus, removes its resources, routes, and redirects, and burns the Sui object, returning the storage rebate. It is irreversible; republishing gives a new object ID. Blobs stored with `--permanent` stay until they expire.

## Viewing the site

`wal.app` serves only mainnet sites that have a SuiNS name (`<name>.wal.app`); it does not serve base36 subdomains. Base36 URLs work only on a self-hosted portal. Testnet sites need a self-hosted portal; see the `walrus-sites/portal` skill.

## Common mistakes

- **Very low `--epochs`.** Blobs expire and the site 404s. Redeploy with `--epochs max`.
- **Deploying `src/` or stale output.** Run `npm run build` and deploy `dist/`.
- **Using `publish` for updates.** It creates a new site and URL every time. Use `deploy`.
- **Leaving `ws-resources.json` only in the build output.** The build wipes the `object_id`, so the next deploy creates a new site.
- **Testnet deploy without `--context testnet`.** The shipped config defaults to mainnet.
