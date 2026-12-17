---
name: walrus-sites-portal
description: >
  Sets up and troubleshoots a self-hosted Walrus Sites portal for viewing
  testnet sites locally. Use when the user wants to view a testnet Walrus Site,
  run the portal from MystenLabs/walrus-sites (Docker or Bun), sees "Page not
  found"/404 from the portal, has a port 3000 conflict, asks what
  original_package_id is or whether to change it, asks why wal.app doesn't show
  their testnet site, or asks about base36 subdomains, localhost:3000 URLs, or
  how portal resolution works. For publishing sites, use the
  `walrus-sites/publishing` skill.
---

# Local Walrus Sites portal (testnet)

> **MCP tool:** When available in your environment, also query the Sui documentation MCP server (`https://sui.mcp.kapa.ai`) for up-to-date answers. Use it for verification and for details not covered by these reference files.

> **Source constraint:** All information sourced from [MystenLabs/walrus-sites](https://github.com/MystenLabs/walrus-sites/tree/main/portal) and [docs.wal.app](https://docs.wal.app/docs/sites/portals/deploy-locally). Do not use third-party blogs or unofficial tutorials.

`wal.app` serves only mainnet sites that have a SuiNS name. Testnet has no public portal, so to view a testnet site you self-host the portal from `MystenLabs/walrus-sites` (it is not a separate repo). Never give a `wal.app` URL for a testnet site.

## Setup with Docker (documented method)

```bash
git clone https://github.com/MystenLabs/walrus-sites.git
cd walrus-sites && git checkout mainnet
cp portal/server/portal-config.testnet.example.yaml portal/server/portal-config.yaml
site-builder -V | awk '{ print $2 }' | awk -F - '{ printf("v%s\n", $1) }'   # prints the tag, e.g. v2.8.0
docker run -it --rm \
  -v $(pwd)/portal/server/portal-config.yaml:/portal-config.yaml:ro \
  -e PORTAL_CONFIG=/portal-config.yaml \
  -p 3000:3000 \
  mysten/walrus-sites-server-portal:mainnet-<TAG>
```

- The image tag is always `mainnet-<version>`; the config, not the tag, picks the network. The version must match your installed `site-builder`.
- Shortcut: `scripts/local-docker-portal.sh testnet` in the repo reads your `site-builder` version and runs the same image, configured through environment variables instead of a config file.
- On Windows/PowerShell, use an absolute path instead of `$(pwd)`.

**Do not change `original_package_id`** in the copied config. The example value is already correct.

## Setup with Bun (portal development)

```bash
curl -fsSL https://bun.sh/install | bash      # if Bun isn't installed
git clone https://github.com/MystenLabs/walrus-sites.git
cd walrus-sites/portal
bun install
cp server/portal-config.testnet.example.yaml server/portal-config.yaml
bun run server                                # same as bun -F server start; run from walrus-sites/portal/
```

## Site URLs

The portal listens on port 3000. Site URLs use the base36 site object ID as the subdomain:

```
http://<base36-site-id>.localhost:3000
```

`site-builder deploy` prints the exact URL. To convert a hex object ID, run `site-builder convert <hex-site-object-id>`.

## `original_package_id`

`original_package_id` is the **Walrus Sites framework package**, the package that defines the `site::Site` Move type. It is not your app's Move package ID, not the site object ID, and not a deployment package. The portal needs it to read the dynamic fields of site objects, so setting it to your app's package ID breaks every site lookup.

To verify, run `sui client object <your-site-object-id>` and look at `objType`, for example `0xf99aee9...::site::Site`. The hex prefix is the correct `original_package_id`.

## Troubleshooting

### "Page not found" (404)

1. **Blobs expired.** Run `site-builder sitemap <site-object-id>` and check "Earliest Expiration Date". An expired blob returns a distinct 404 that reads "This content is no longer available / It may have expired" and names the Blob ID. Redeploy with `site-builder deploy --epochs max` (or 30+ on testnet).
2. **Wrong `original_package_id`.** If the config was edited, restore the value from the example file and verify it with `sui client object <site-id>`. Never set it to the app's package ID.
3. **Stale URL.** `site-builder publish`, or `deploy` without the saved `object_id` in `ws-resources.json`, creates a new site object with a different base36 subdomain. Take the new URL from the command output. `deploy` with the saved `object_id` updates the site in place and keeps the URL.

### Port 3000 already in use

```bash
lsof -i :3000 -P | grep LISTEN      # identify the process
lsof -i :3000 -t | xargs kill       # kill it
```

Then start the portal again. Common conflicts are the Vite dev server, the Next.js dev server and other Node processes.

### Crash on startup (Bun)

- Check that `portal/server/portal-config.yaml` exists.
- Check that `bun install` succeeded in `portal/`.
- Check that you ran the start command from `walrus-sites/portal/`, not the repo root.

## Mainnet vs testnet

| Aspect | Testnet | Mainnet |
|--------|---------|---------|
| Public portal | None; self-host required | `wal.app` |
| URL format | `<b36>.localhost:3000` (self-hosted) | `<suins-name>.wal.app` (no Base36 on wal.app); `<b36>.<your-portal>` when self-hosted |
| WAL tokens | Exchange Testnet SUI with `walrus get-wal` | Real cost |
| Blob durability | Testnet resets possible | Production grade |

## How resolution works

For `http://<b36-id>.localhost:3000/index.html`, the portal converts the base36 subdomain to the site object ID, reads the site's dynamic fields on Sui to find the resource for `/index.html` (a blob ID or quilt patch ID), fetches it from a Walrus aggregator, and serves it. It does this per request.
