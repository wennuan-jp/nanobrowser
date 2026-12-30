---
name: package
description: >-
  Builds and packages the Nanobrowser Chrome/Edge extension into `dist/` and
  optionally a release archive in `dist-zip/nanobrowser-<version>.zip`. Use
  when the user asks to build, package, zip, prepare a release archive, or get
  the extension ready to load unpacked in Chrome or Edge.
---

# Package Nanobrowser

Use this skill to build the MV3 extension into `dist/` and/or package it into `dist-zip/nanobrowser-<version>.zip`.

## Prerequisites

- **Node.js**: `>=24.22.1` (see `engines.node` in [package.json](../../../package.json)). Because `.npmrc` sets `engine-strict=true`, older Node versions fail immediately.
- **pnpm**: `10.34.7` (pinned via `packageManager`). If `pnpm` is missing or a different version, use `corepack pnpm`.
- If `node -v` is older than `24.22.1` and `nvm` is installed:
  ```bash
  source ~/.nvm/nvm.sh && nvm use 24
  ```
- Install dependencies if `node_modules/` is missing:
  ```bash
  pnpm install
  ```

## Steps

### 1. (Optional) Run verification checks before a release

Skip for a quick local build, or run when preparing a release zip:

```bash
pnpm type-check && pnpm lint && pnpm test
```

For a release, also check manifest install warnings (requires Chrome for Testing via `pnpm install-chrome`):

```bash
pnpm autorun permission-warnings
```

### 2. Build or package

- **Build unpacked extension (`dist/` only):**
  ```bash
  pnpm build
  ```
- **Build and package release zip (`dist/` + `dist-zip/nanobrowser-<version>.zip`):**
  ```bash
  pnpm zip
  ```
  `wxt.config.ts` writes the archive to `dist-zip/{{name}}-{{version}}.zip` and excludes `**/*.map`.

> **Note:** Production analytics are only enabled when the PostHog key and host env vars from `.env.example` are set. Do not commit `.env` files or credentials.

### 3. Verify the output

1. Confirm `dist/manifest.json` exists.
2. If you ran `pnpm zip`, confirm `dist-zip/nanobrowser-<version>.zip` exists and contains no source maps:
   ```bash
   ls -lh dist/manifest.json dist-zip/*.zip
   unzip -l dist-zip/*.zip | grep '\.map$' || echo "No source maps in zip"
   ```
3. Report the output path(s) and, for local testing, remind the user:
   - Open `chrome://extensions` (or `edge://extensions`).
   - Enable **Developer mode**.
   - Click **Load unpacked** and select `dist/` (or click **Reload** on the existing Nanobrowser card).

## Clean rebuild

If stale build artifacts cause issues:

```bash
pnpm clean && pnpm build
```
