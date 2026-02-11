---
name: Walrus Testnet Site Builder Setup
description: Complete guide to setting up the Walrus site-builder CLI from scratch, deploying static websites to Sui testnet, configuring routes and metadata, hosting a portal on Koyeb (free), and troubleshooting every common error encountered during deployment.
---

# Walrus Testnet Site Builder Setup

End-to-end guide for deploying decentralized static websites to Walrus on Sui testnet. Covers tool installation, wallet configuration, building, deploying, clean-URL routing, free cloud-hosted portal setup, and comprehensive error handling.

## Step 1: Install the Sui CLI

Install Sui using the official `suiup` installer:

```sh
curl -sSf https://sui.io/install.sh | sh
```

Add the binary to your PATH (add to `~/.zshrc` or `~/.bashrc`):

```sh
export PATH="$HOME/.sui/bin:$PATH"
```

Verify and switch to testnet:

```sh
sui --version
sui client switch --env testnet
```

If testnet isn't configured yet:

```sh
sui client new-env --alias testnet --rpc https://fullnode.testnet.sui.io:443
sui client switch --env testnet
```

Get testnet SUI tokens:

```sh
sui client faucet
```

Confirm your balance:

```sh
sui client gas
```

## Step 2: Install Walrus CLI and Site Builder

Install both the Walrus CLI and site-builder for **testnet**:

```sh
curl -sSf https://install.wal.app | sh -s -- -n testnet
```

This installs:
- `walrus` — the storage CLI for blob operations
- `site-builder` — the website deployment CLI

Verify installation:

```sh
walrus --version
site-builder --version
```

If the commands aren't found, add the install directory to PATH:

```sh
export PATH="$HOME/.walrus/bin:$PATH"
```

## Step 3: Prepare Your Static Site

### For Next.js Projects

Add static export to `next.config.ts`:

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'export',
};

export default nextConfig;
```

Build:

```sh
npm run build
# Creates an out/ directory with static HTML, CSS, JS
```

### For Any Static Site

Ensure all your files are in a single output directory (e.g., `out/`, `dist/`, `build/`). The directory must contain an `index.html` at the root.

### Clean Build Artifacts

Remove debug files that waste gas and storage:

```sh
# Remove source maps
find out -name "*.map" -type f -delete

# Remove Turbopack debug files (Next.js)
find out -name "__next.*" -type f -delete

# Remove text files
find out -name "*.txt" -type f -delete
```

### Verify File Count

Large deployments cost more gas and may fail. Check your file count:

```sh
find out -type f | wc -l
# Recommended: under 50 files for smooth testnet deployment
```

Check total size:

```sh
du -sh out/
# Recommended: under 10MB for testnet
```

## Step 4: Configure ws-resources.json

Create `out/ws-resources.json` before your first deployment to configure routes, headers, metadata, and ignored files.

### Minimal Configuration

```json
{
  "site_name": "My Site"
}
```

### Full Configuration

```json
{
  "site_name": "My Site",
  "routes": {
    "/about": "/about.html",
    "/blog": "/blog.html",
    "/contact": "/contact.html"
  },
  "headers": {
    "/index.html": {
      "Cache-Control": "no-cache"
    }
  },
  "metadata": {
    "link": "https://mysite.example.com",
    "description": "A decentralized website on Walrus",
    "project_url": "https://github.com/user/repo",
    "creator": "YourName"
  },
  "ignore": [
    "/.env",
    "/node_modules/*",
    "/*.map"
  ]
}
```

### Route Mapping (Critical for Clean URLs)

Static site generators output `.html` files (e.g., `/about.html`), but users expect clean URLs (`/about`). Routes solve this:

```json
{
  "routes": {
    "/about": "/about.html",
    "/skill/nft": "/skill/nft.html",
    "/skill/objects": "/skill/objects.html"
  }
}
```

**How routes work on the portal:**
1. Browser requests `/about`
2. Portal can't find an exact resource named `/about` on Walrus
3. Portal checks on-chain Routes object
4. Pattern `/about` matches → serves `/about.html`

**For Single-Page Applications (SPA):**

```json
{
  "routes": {
    "/*": "/index.html"
  }
}
```

The wildcard `/*` becomes `.*` regex. The portal always picks the most specific (longest) matching pattern.

### Ignoring Files

Exclude files from being uploaded to Walrus:

```json
{
  "ignore": [
    "/.env",
    "/drafts/*",
    "/node_modules/*"
  ]
}
```

## Step 5: Deploy to Testnet

### First Deployment

```sh
site-builder deploy --epochs 1 ./out
```

- `--epochs 1` — stores content for 1 epoch (testing)
- `--epochs max` — maximum storage duration
- Output includes:
  - **Site Object ID** (hex, e.g., `0x5a94...`)
  - **b36 URL** (e.g., `299vukm...localhost:3000`)
  - Object ID is saved to `out/ws-resources.json`

### Update an Existing Site

If `ws-resources.json` has the `object_id`:

```sh
site-builder update --epochs 1 ./out
```

Or specify explicitly:

```sh
site-builder update --epochs 1 ./out <SITE_OBJECT_ID>
```

### Dry Run (Estimate Costs)

```sh
site-builder deploy --epochs 1 --dry-run ./out
```

### What Happens During Deployment

1. Files from `out/` are uploaded as **blobs** to Walrus decentralized storage
2. A **Site object** is created on Sui containing:
   - References to all uploaded blobs (resource paths → blob IDs)
   - Route mappings from `ws-resources.json`
   - Headers and metadata
3. The Site Object ID is written back to `out/ws-resources.json`

## Step 6: View Your Site

### Option A: Local Portal (Development)

Testnet sites need a self-hosted portal (wal.app is mainnet only).

**Install Bun:**

```sh
curl -fsSL https://bun.sh/install | bash
export PATH="$HOME/.bun/bin:$PATH"
```

**Clone and run the portal:**

```sh
git clone https://github.com/MystenLabs/walrus-sites.git
cd walrus-sites/portal
bun install
```

**Create `portal/server/.env`:**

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

**Run:**

```sh
bun run server
```

**Access at:**

```
http://<b36-site-id>.localhost:3000
```

> **Important:** Use Chrome — it resolves `*.localhost` subdomains automatically.

### Option B: Free Cloud Portal on Koyeb (Public Access)

Host a portal for free on Koyeb (no credit card required).

**1. Fork the walrus-sites repo** to your GitHub account.

**2. Add a `Dockerfile` at the repo root:**

```dockerfile
FROM oven/bun:1.2.5 AS base
WORKDIR /usr/src/app

FROM base AS install
RUN apt-get update -y && apt-get install -y ca-certificates
RUN mkdir -p /temp/prod
COPY portal/package.json portal/bun.lock /temp/prod/
COPY portal/common /temp/prod/common
COPY portal/server /temp/prod/server
COPY portal/worker /temp/prod/worker
RUN cd /temp/prod && bun install --frozen-lockfile

FROM base AS release
COPY --from=install /temp/prod/node_modules node_modules
COPY --from=install /temp/prod/package.json .
COPY --from=install /temp/prod/common ./common
COPY --from=install /temp/prod/server ./server

# IMPORTANT: ENV vars MUST be in the release stage!
# Multi-stage Docker builds do NOT inherit ENV across stages.
ENV ENABLE_ALLOWLIST=false
ENV ENABLE_BLOCKLIST=false
ENV LANDING_PAGE_OID_B36=<your-site-b36-id>
ENV PORTAL_DOMAIN_NAME_LENGTH=<length-of-your-koyeb-hostname>
ENV PREMIUM_RPC_URL_LIST=https://fullnode.testnet.sui.io:443
ENV RPC_URL_LIST=https://fullnode.testnet.sui.io:443
ENV SUINS_CLIENT_NETWORK=testnet
ENV AGGREGATOR_URL=https://aggregator.walrus-testnet.walrus.space
ENV SITE_PACKAGE=0xf99aee9f21493e1590e7e5a9aea6f343a1f381031a04a732724871fc294be799
ENV B36_DOMAIN_RESOLUTION_SUPPORT=true
ENV NODE_ENV=production

USER bun
EXPOSE 3000/tcp
CMD [ "bun", "run", "server" ]
```

**3. Patch `portal/server/src/main.ts`** — replace the final 404 fallback (last 5 lines of the `main` function) with a landing page fallback:

```typescript
// Fallback: serve the landing page when domain parsing fails
// (e.g., behind reverse proxies where req.url has internal hostname)
console.log("Fallback: serving the landing page from walrus...");
const fallbackUrlFetcher = config.enableAllowlist ? premiumUrlFetcher : standardUrlFetcher;
const fallbackResponse = await fallbackUrlFetcher.resolveDomainAndFetchUrl(
    {
        subdomain: config.landingPageOidB36,
        path: parsedUrl?.path ?? "/index.html",
    },
    Base36toHex(config.landingPageOidB36),
    blocklistChecker,
);
return fallbackResponse;
```

**4. Calculate `PORTAL_DOMAIN_NAME_LENGTH`:**

```sh
echo -n "your-app-name.koyeb.app" | wc -c
# Use this number in the Dockerfile ENV
```

**5. Deploy on Koyeb:**
- Sign up at [koyeb.com](https://www.koyeb.com/) with GitHub (no card)
- Create service → Docker → your forked repo
- Dockerfile path: `Dockerfile` (root)
- Exposed port: `3000`
- Deploy

**Key gotchas for Koyeb hosting:**
- `PORTAL_DOMAIN_NAME_LENGTH` must match your full Koyeb hostname length
- ENV vars must be in the Docker `release` stage (not `install`)
- The portal needs the fallback patch because Koyeb's proxy affects domain parsing
- Free tier (512MB RAM) is sufficient for the portal

## Site Object Lifecycle

### Check Site Status

```sh
sui client object <SITE_OBJECT_ID>
```

### Extend Storage

```sh
site-builder extend --epochs 5 <SITE_OBJECT_ID>
```

### Delete a Site

```sh
site-builder delete <SITE_OBJECT_ID>
```

## Error Reference

### `InsufficientGas`

**Cause:** Transaction too large (too many files or large individual files).

**Fix:**
```sh
# 1. Check balance
sui client gas

# 2. Get more tokens
sui client faucet

# 3. Reduce deployment size
find out -name "*.map" -type f -delete
find out -name "__next.*" -type f -delete

# 4. Check file count (aim for < 50)
find out -type f | wc -l
```

### `site-builder: command not found`

**Fix:**
```sh
# Reinstall
curl -sSf https://install.wal.app | sh -s -- -n testnet

# Add to PATH
export PATH="$HOME/.walrus/bin:$PATH"
```

### Portal Returns 404 for All Pages

**Cause:** Missing route mappings in `ws-resources.json`.

**Fix:** Add explicit routes mapping clean URLs to `.html` files:
```json
{
  "routes": {
    "/about": "/about.html",
    "/contact": "/contact.html"
  }
}
```

Then redeploy: `site-builder update --epochs 1 ./out`

### Portal Returns 404 on Koyeb

**Cause 1:** ENV vars in wrong Docker stage.
Docker multi-stage builds don't inherit ENV. All config must be in the `release` stage.

**Cause 2:** Missing `PORTAL_DOMAIN_NAME_LENGTH`.
Without this, the portal misidentifies the Koyeb app name as a site subdomain and tries to resolve it via SuiNS.

**Cause 3:** Missing fallback patch in `main.ts`.
Behind reverse proxies, domain parsing may fail. The fallback ensures the landing page site is always served.

### `*.localhost` Not Resolving

**Cause:** Browser doesn't support `*.localhost` subdomains.

**Fix:** Use Chrome (auto-resolves) or access via `http://localhost:3000` directly (serves the landing page configured in `LANDING_PAGE_OID_B36`).

### "The site routes were left unchanged"

This message during `site-builder update` means your route config hasn't changed since last deploy. If you expected routes to update, verify your `ws-resources.json` has the correct `routes` field.

### Duplicate Blob Warnings

```
Multiple blob objects found for blob_id xyz. Using 0xabc instead of 0xdef.
```

These are harmless warnings. Clean up duplicates:
```sh
walrus delete --object-ids <duplicate_object_id>
```

## Testnet vs Mainnet Reference

| Config | Testnet | Mainnet |
|--------|---------|---------|
| **Portal** | Self-hosted or Koyeb | wal.app |
| **Install flag** | `-n testnet` | (default) |
| **RPC** | `fullnode.testnet.sui.io` | `fullnode.mainnet.sui.io` |
| **Aggregator** | `aggregator.walrus-testnet.walrus.space` | `aggregator.walrus-mainnet.walrus.space` |
| **SITE_PACKAGE** | `0xf99aee9f...` | `0x26eb7ee...` |
| **Gas** | Free (faucet) | Real SUI |
| **Install** | `curl -sSf https://install.wal.app \| sh -s -- -n testnet` | `curl -sSf https://install.wal.app \| sh` |

## Quick Reference: Full Deployment Flow

```sh
# 1. Install tools
curl -sSf https://install.wal.app | sh -s -- -n testnet

# 2. Configure Sui for testnet
sui client switch --env testnet
sui client faucet

# 3. Build your site
npm run build  # or your build command

# 4. Clean artifacts
find out -name "*.map" -type f -delete

# 5. Create ws-resources.json with routes
cat > out/ws-resources.json << 'EOF'
{
  "site_name": "My Site",
  "routes": {
    "/about": "/about.html"
  }
}
EOF

# 6. Deploy
site-builder deploy --epochs 1 ./out

# 7. Update (subsequent deployments)
site-builder update --epochs 1 ./out
```
