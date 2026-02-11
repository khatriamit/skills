---
name: Walrus Sites Deployment
description: Deploy static websites to Walrus decentralized storage on Sui testnet — building static exports, using the site-builder CLI, configuring ws-resources.json with routes and headers, setting up a local portal, and managing site updates.
---

# Walrus Sites Deployment

Walrus Sites lets you publish fully decentralized websites using Sui for metadata/ownership and Walrus for file storage. This skill covers deploying a static site to testnet and setting up a local portal to view it.

## Prerequisites

- **Sui CLI** configured for testnet (`sui client switch --env testnet`)
- **Walrus CLI** installed and configured
- **site-builder CLI** installed
- Testnet SUI tokens for gas (use `sui client faucet`)

## Prepare a Static Site

### Next.js Static Export

Add `output: 'export'` to `next.config.ts`:

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'export',
};

export default nextConfig;
```

Build the static output:

```sh
npm run build
# Creates an `out/` directory with static HTML, CSS, JS
```

### Clean Build Artifacts

Remove unnecessary Turbopack debug files before deploying:

```sh
find out -name "__next.*" -type f -delete
find out -name "*.txt" -type f -delete
find out -name "*.map" -type f -delete
```

### Verify File Count

Keep the total file count manageable to avoid gas issues:

```sh
find out -type f | wc -l
# Aim for under 50 files for smooth deployment
```

## Deploy with site-builder

### Initial Deployment

```sh
site-builder deploy --epochs 1 ./out
```

- `--epochs 1` stores content for 1 epoch (short-lived, good for testing)
- Use `--epochs max` for maximum duration
- The command outputs a **Site Object ID** and saves it to `out/ws-resources.json`

### Update an Existing Site

```sh
site-builder update --epochs 1 ./out <SITE_OBJECT_ID>
```

Or if `ws-resources.json` already has the `object_id`:

```sh
site-builder update --epochs 1 ./out
```

### Dry Run (Cost Estimate)

```sh
site-builder deploy --epochs 1 --dry-run ./out
```

## Configuring ws-resources.json

The `ws-resources.json` file in your `out/` directory controls routes, headers, metadata, and more.

### Full Structure

```json
{
  "object_id": "0x...",
  "site_name": "My Awesome Site",
  "routes": {
    "/about": "/about.html",
    "/docs": "/docs.html"
  },
  "headers": {
    "/index.html": {
      "Content-Type": "text/html",
      "Cache-Control": "no-cache"
    }
  },
  "metadata": {
    "link": "https://mysite.wal.app",
    "description": "A decentralized website on Walrus",
    "project_url": "https://github.com/my/project",
    "creator": "MyName"
  },
  "ignore": [
    "/drafts/*",
    "/.env"
  ]
}
```

### Route Mapping for Clean URLs

Static site generators output `.html` files (e.g., `/skill/nft.html`), but users expect clean URLs (`/skill/nft`). The Walrus Sites portal resolves clean URLs using on-chain routes.

Each route maps a **URL pattern** to an **actual resource path**:

```json
{
  "routes": {
    "/skill/nft": "/skill/nft.html",
    "/skill/objects": "/skill/objects.html",
    "/about": "/about.html"
  }
}
```

**How it works:**
1. Portal receives request for `/skill/nft`
2. Exact resource `/skill/nft` not found on Walrus
3. Portal checks on-chain Routes object
4. Pattern `/skill/nft` matches → serves `/skill/nft.html`

### Wildcard Routes (SPA Catch-All)

For single-page applications, use a wildcard to send all unmatched paths to the root page:

```json
{
  "routes": {
    "/*": "/index.html"
  }
}
```

**Note:** Wildcards use `*` which becomes `.*` in regex. The portal picks the most specific (longest) matching pattern.

### Ignoring Files

Exclude files from deployment:

```json
{
  "ignore": [
    "/drafts/*",
    "/.env",
    "/node_modules/*"
  ]
}
```

## Setting Up a Local Portal

Testnet sites require a self-hosted portal (wal.app is mainnet only).

### Clone and Install

```sh
git clone https://github.com/MystenLabs/walrus-sites.git
cd walrus-sites/portal
```

Install Bun (required by the portal):

```sh
curl -fsSL https://bun.sh/install | bash
```

Install dependencies:

```sh
bun install
```

### Configure the Portal for Testnet

Create `portal/server/.env`:

```env
ENABLE_ALLOWLIST=false
ENABLE_BLOCKLIST=false
LANDING_PAGE_OID_B36=<your-site-b36-id>
PREMIUM_RPC_URL_LIST=https://fullnode.testnet.sui.io:443
RPC_URL_LIST=https://fullnode.testnet.sui.io:443
SUINS_CLIENT_NETWORK=testnet
AGGREGATOR_URL=https://aggregator.walrus-testnet.walrus.space
SITE_PACKAGE=0xf99aee9f21493e1590e7e5a9aea6f343a1f381031a04a732724871fc294be799
B36_DOMAIN_RESOLUTION_SUPPORT=true
```

The `LANDING_PAGE_OID_B36` is the base36-encoded Site Object ID, shown in the `site-builder` output URL.

### Run the Portal

```sh
bun run server
```

The portal runs on **port 3000**. Access your site at:

```
http://<b36-site-id>.localhost:3000
```

**Important:** Use **Chrome** — it resolves `*.localhost` subdomains automatically.

## Handling Common Issues

### InsufficientGas Error

This usually means the transaction is too large (too many files or large files):

```sh
# Check your SUI balance
sui client gas

# Request more from faucet
sui client faucet

# Clean unnecessary files from out/ before deploying
find out -name "*.map" -type f -delete
```

### Routing Not Working

If pages return "not found" on the portal:

1. **Check resource names:** The portal looks up exact paths. `/skill/nft` needs a matching route to `/skill/nft.html`.
2. **Add routes in ws-resources.json** mapping clean URLs → `.html` files.
3. **Redeploy:** `site-builder update --epochs 1 ./out <SITE_OBJECT_ID>`
4. **Verify:** The update output should say "The site routes were modified."

### Portal Path Resolution

The portal resolves URLs in this order:

1. **Exact match** — looks up the exact resource path (e.g., `/skill/nft.html`)
2. **Route matching** — checks on-chain Routes object for pattern matches
3. **404.html fallback** — serves your custom 404 page if deployed
4. **Portal default 404** — generic "page not found"

The root path `/` automatically maps to `/index.html`.

## Site Object Lifecycle

### Checking Site Status

```sh
# View the site object on-chain
sui client object <SITE_OBJECT_ID>
```

### Deleting a Site

```sh
site-builder delete <SITE_OBJECT_ID>
```

### Extending Blob Lifetime

```sh
# Extend storage duration before expiry
site-builder extend --epochs 5 <SITE_OBJECT_ID>
```

## Testnet vs Mainnet

| Feature | Testnet | Mainnet |
|---------|---------|---------|
| **Portal** | Self-hosted (local) | wal.app |
| **RPC** | `fullnode.testnet.sui.io` | `fullnode.mainnet.sui.io` |
| **Aggregator** | `aggregator.walrus-testnet.walrus.space` | `aggregator.walrus-mainnet.walrus.space` |
| **SITE_PACKAGE** | `0xf99aee9...` | `0x26eb7ee...` |
| **Gas** | Free (faucet) | Real SUI required |

## Key Takeaways

1. **`output: 'export'`** in Next.js creates deployable static files
2. **Clean build artifacts** before deploying to avoid gas issues
3. **ws-resources.json** controls routes, headers, metadata, and ignored files
4. **Route mappings** are essential for clean URLs with static HTML files
5. **Local portal** required for testnet (wal.app is mainnet only)
6. Portal resolves paths: exact match → route pattern → 404 fallback
7. **`site-builder update`** redeploys without creating a new site object
