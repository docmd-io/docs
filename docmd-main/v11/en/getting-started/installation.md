---
title: "Installation"
description: "Run docmd with zero installation via npx @docmd/core, install locally or globally on Node.js 20+, or run via Docker and browser bundles."
type: guide
---

You can run `docmd` immediately with `npx @docmd/core dev` without installing anything permanently, or install `@docmd/core` locally in a repository or globally on **Node.js 20+**. No Python, Ruby, or native build toolchain is required for the default JavaScript engine.

## Local installation

Installing `@docmd/core` as a development dependency pins the compiler version inside your repository so every contributor and CI runner gets identical builds.

::: code-group
```bash [npm]
npm install -D @docmd/core
npx docmd init
```
```bash [pnpm]
pnpm add -D @docmd/core
pnpm exec docmd init
```
```bash [yarn]
yarn add -D @docmd/core
yarn docmd init
```
```bash [Bun]
bun add -D @docmd/core
bunx docmd init
```
:::

::: callout tip "Package scripts" icon:sparkles
Add `"docs:dev": "docmd dev"` and `"docs:build": "docmd build"` to your `package.json` so your team can run builds without prefixing `npx`.
:::

## Global installation

Install `@docmd/core` globally to run `docmd` in any directory without adding a `package.json`.

::: code-group
```bash [npm]
npm install -g @docmd/core
```
```bash [pnpm]
pnpm add -g @docmd/core
```
```bash [yarn]
yarn global add @docmd/core
```
```bash [Bun]
bun add -g @docmd/core
```
:::

Once installed, call `docmd` directly:

```bash
docmd dev
docmd build
docmd doctor
```

## Docker image

Run `docmd` without installing Node.js locally using the official multi-architecture container image (`linux/amd64` and `linux/arm64`):

```bash
docker pull ghcr.io/docmd-io/docmd:latest
docker run --rm -v "$(pwd)/docs:/docs" -v "$(pwd)/site:/site" ghcr.io/docmd-io/docmd:latest build
```

See the [Docker Deployment Guide](../deployment/docker.md) for Docker Compose and production server setups.

## Browser bundle

Load the isomorphic parser directly in a web application via CDN when building live editors, CMS previews, or in-app documentation drawers:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

For `docmd.compile()` usage and DOM events, see the [Browser & Events API](../api/browser.md).

## Troubleshooting

### Permission errors on macOS and Linux

Avoid running global installs with `sudo`. If npm reports `EACCES` permission errors, install Node.js through a version manager such as [nvm](https://github.com/nvm-sh/nvm) or [fnm](https://github.com/Schniz/fnm).

### PowerShell execution policy on Windows

If Windows blocks running the `docmd` script in PowerShell, open PowerShell as Administrator and allow signed local scripts for your user:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Related

::: grids
    ::: grid
        ::: tile "Quick Start" url:"./quick-start.md" icon:"rocket" description:"Preview and build your first site in under a minute." /:::
    :::
    ::: grid
        ::: tile "CLI Commands" url:"../reference/cli-commands.md" icon:"terminal" description:"Complete reference for all 14 CLI commands and flags." /:::
    :::
:::
