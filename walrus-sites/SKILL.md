---
name: walrus-sites
description: >
  Deploys, updates, and serves static websites on Walrus Sites with the site-builder CLI.
  Use when the user wants to deploy or redeploy a frontend or dApp to Walrus Sites;
  configure ws-resources.json (SPA routes, HTTP redirects such as 301/302, headers,
  metadata); fix 404s on deep links or expired sites; run a local portal for testnet;
  set up SuiNS or DNS custom domains; or automate deploys with GitHub Actions. Also use
  when CI creates a new site object on every deploy instead of updating the existing one,
  or when the user mentions site-builder, walrus-sites, portal, object ID, or --epochs.
  For raw blob upload/download without Sites, use walrus-cli or walrus-http-api.
---

# Walrus Sites

## Quick start

```bash
npm run build                                   # or your framework's build
site-builder deploy ./dist --epochs max         # create or update the site
git add ws-resources.json && git commit -m "Track Walrus site object ID"
```

`site-builder deploy` is the default command; do not use the legacy `publish`/`update`. It updates an existing site when it finds an object ID, from `--object-id <OBJECT_ID>` or from `object_id` in `ws-resources.json`. With no object ID it creates a new site and writes that ID into `ws-resources.json`.

`--epochs` is required. The maximum is 53 epochs (about 53 days on testnet, about 2 years on mainnet), and `max` selects it. If a flag is rejected, run `site-builder deploy --help`: the docs' tutorial shows `--object-ids`, while the reference page shows `--object-id`.

Deploy checklist:
- [ ] Build the site and deploy the output dir (`dist/`, `build/`, `out/`), not the repo root.
- [ ] Use `--epochs max`.
- [ ] Put `ws-resources.json` in the deployed dir and commit it. For Next.js, use `public/`.
- [ ] After changing `ws-resources.json`, redeploy with `site-builder deploy`.
- [ ] Verify in a private window, because portals and CDNs cache aggressively.

## Task: SPA deep links return 404

Navigating straight to `/dashboard` makes the portal look up a `/dashboard` resource, and that resource does not exist. To fix it:

1. Add a fallback route to `ws-resources.json`.
2. Redeploy with `site-builder deploy` so the change reaches the site.

```json
{ "routes": { "/*": "/index.html" } }
```

Rules for routes:
- `routes` is client-side routing only. It is separate from `redirects`, which issue real HTTP redirects.
- More specific patterns win over `/*`.
- Wildcards may appear only at the end of a pattern: `/path/*` works, `/path/*/to` does not.
- Route targets must exist among the deployed files.

Example answer shape:
> Add `"routes": { "/*": "/index.html" }` to `ws-resources.json` in your build output, then run `site-builder deploy ./dist --epochs max` again. Routes are client-side only (unlike `redirects`), and a more specific route such as `/docs/*` takes precedence over `/*`.

## Task: HTTP redirects (301/302/308)

Walrus Sites does support server-side redirects. Never say that it cannot. Add a `redirects` field to `ws-resources.json` and redeploy. The rules are stored as dynamic fields on the `Site` object, and the portal evaluates them before fetching any resource.

```json
{
  "redirects": {
    "/old-page": { "location": "/new-page", "status_code": 301 },
    "/walrus-docs": { "location": "https://docs.wal.app", "status_code": 301 },
    "/legacy/**/*": { "location": "/index.html", "status_code": 302 }
  }
}
```

- `location` is either a site path or a full URL.
- `status_code` is usually `301`, `302`, or `308`.
- Patterns are glob-style: `*` matches one path segment, and `**/*` matches any number of segments.
- The public portal allows at most 3 redirect hops; self-hosted portals can configure the limit.
- Framework redirect plugins that run at request time do not work.

## Task: CI deploys create a new site every time

Cause: the CI checkout has no `ws-resources.json`, so `site-builder deploy` finds no `object_id` and publishes a new site.

Fix it in one of these ways:
- Commit `ws-resources.json` to the repository.
- For Next.js, put it in `public/`.
- Target the existing site explicitly with `--object-id <SITE_OBJECT_ID>`.

GitHub Action:

```yaml
- uses: MystenLabs/walrus-sites-github-actions/deploy@v3
  with:
    DIST: ./dist
    SUI_NETWORK: testnet
    EPOCHS: 30
    SUI_ADDRESS: ${{ secrets.SUI_ADDRESS }}
    SUI_KEYSTORE: ${{ secrets.SUI_KEYSTORE }}
```

CI checklist:
- [ ] Add auth secrets: `SUI_ADDRESS` + `SUI_KEYSTORE`, or `SUI_BECH32_PRIVATE_KEY`, or `SUI_SECRET_PHRASE`.
- [ ] Deploy on each push; there is no watch mode.
- [ ] Commit `ws-resources.json`, or pass `GITHUB_TOKEN` so the action opens a PR with it after the first deploy.

## Task: expired site or portal 404

An expired blob gives a 404 reading "This content is no longer available / It may have expired" that names the Blob ID. A normal not-found page looks different. To fix it:

1. Run `site-builder sitemap <OBJECT_ID>` to check expiry dates.
2. Redeploy with `--epochs max`.

`--permanent` only prevents deletion; it does not extend storage. For other portal 404s, see `portal/SKILL.md`.

## Other commands

| Command | Purpose |
|---|---|
| `site-builder list-directory <DIR>` | Preview what would be uploaded |
| `site-builder update-resources` | Add or update resources |
| `site-builder destroy <OBJECT_ID>` | Remove a site |
| `site-builder convert <HEX>` | Hex object ID to Base36 |

## Custom domains

- **SuiNS:** set the SuiNS name record's `walrusSiteId` to the site object, using SuiNS tooling. `<name>.wal.app` then resolves to the site. `site_name` in `ws-resources.json` is only the on-chain display name and does not configure SuiNS. A `.sui` name costs about $10/year.
- **DNS:** CNAME to a portal. See https://docs.wal.app/docs/sites/dns-configuration.

## Gotchas

- **wal.app limits.** `wal.app` serves only Mainnet sites that have a SuiNS name, and nested subnames do not resolve. For testnet, self-host the portal from `MystenLabs/walrus-sites`.
- **Portal package ID.** The portal's `original_package_id` must be the Walrus Sites framework package (`site::Site`), not your app's package. Do not change it unless the framework was upgraded.
- **Port 3000.** The portal fails silently if port 3000 is taken.
- **Next.js.** Build with `output: "export"` and `images: { unoptimized: true }`, then deploy `out/`. API routes, server actions, and SSR do not run.
- **Static and public only.** Never include secrets. Custom headers apply per exact resource path. PWAs and service-worker portals on iOS are limited.
- **Large `.wasm` 503s** (`upstream connect error...`) come from the portal idle timeout. Tune `AGGREGATOR_REQUEST_TIMEOUT_MS` / `PORTAL_IDLE_TIMEOUT_MAX_S`.
- **Windows/PowerShell.** Use absolute paths instead of `$(pwd)` in Docker commands.
- **Toolchain.** `suiup` installs and pins `sui`, `walrus`, and `site-builder` together.

## Reference

- `publishing/SKILL.md`: full deploy, update and destroy details, `ws-resources.json`, `sitemap`, and site-builder errors.
- `portal/SKILL.md`: local portal setup, `portal-config.yaml`, URL format, and mainnet vs testnet.
- Production guide: https://docs.wal.app/docs/sites/production
