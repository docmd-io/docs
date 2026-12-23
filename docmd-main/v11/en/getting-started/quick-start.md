---
title: "Quick Start"
description: "Create a static documentation website from any folder of Markdown files in under a minute using npx @docmd/core dev with zero configuration required."
keywords: ["create documentation from markdown", "quickstart", "zero-config docs", "docmd cli"]
type: guide
---

To turn any folder of Markdown (`.md`) files into a live documentation website with search, dark mode, and sidebar navigation, run `npx @docmd/core dev` on Node.js 20+. No configuration file, React setup, or bundler boilerplate is required; run `npx @docmd/core build` to compile static HTML into `site/` ready for GitHub Pages, Cloudflare Pages, Netlify, Vercel, or any static host.

## Start a zero-config preview

Run the development server inside a directory with `.md` files:

::: code-group
```bash [npm]
npx @docmd/core dev
```
```bash [pnpm]
pnpm dlx @docmd/core dev
```
```bash [yarn]
yarn dlx @docmd/core dev
```
```bash [Bun]
bunx @docmd/core dev
```
:::

Your site opens at `http://127.0.0.1:3000`. If port `3000` is busy, `docmd` binds to the next open port automatically. Pass `--no-open` to skip opening a browser tab.

During a zero-config run, `docmd` resolves these essentials automatically:

- **Source directory**: scans `docs/`, `src/docs/`, `documentation/`, `content/`, or root `.md` files
- **Sidebar navigation**: builds a nested tree from your folder hierarchy
- **Page titles**: reads YAML frontmatter `title` or falls back to the first `H1` heading
- **Search index**: generates an offline MiniSearch index for all pages
- **Incremental cache**: writes build state to `.docmd/` for fast rebuilds on save

## Scaffold a configured project

To create a starter `docs/` folder, `.gitignore`, and a typed `docmd.config.json` (complete with `$schema`, `template`, `theme`, and `cloud` keys), run `init`:

::: code-group
```bash [npm]
npx @docmd/core init
```
```bash [pnpm]
pnpm dlx @docmd/core init
```
```bash [yarn]
yarn dlx @docmd/core init
```
```bash [Bun]
bunx @docmd/core init
```
:::

Pass `-y` to accept defaults without interactive prompts, or `--force` to overwrite an existing scaffold.

## Build and verify for production

Compile your Markdown into a static site inside `./site/`, then run `doctor` to verify links, configuration, and static security headers:

::: code-group
```bash [npm]
npx @docmd/core build && npx @docmd/core doctor
```
```bash [pnpm]
pnpm dlx @docmd/core build && pnpm dlx @docmd/core doctor
```
```bash [yarn]
yarn dlx @docmd/core build && yarn dlx @docmd/core doctor
```
```bash [Bun]
bunx @docmd/core build && bunx @docmd/core doctor
```
:::

Deploy `./site/` to GitHub Pages, Cloudflare Pages, Vercel, Netlify, or any static file host.

## Related

::: grids
    ::: grid
        ::: tile "Installation" url:"./installation.md" icon:"download" description:"Install locally, globally, via Docker, or in the browser." /:::
    :::
    ::: grid
        ::: tile "Project Structure" url:"./project-structure.md" icon:"folder-tree" description:"Understand how folders and files map to clean URLs." /:::
    :::
    ::: grid
        ::: tile "Configuration Overview" url:"../configuration/index.md" icon:"settings" description:"Customise templates, navigation, plugins, and Cloud Relay." /:::
    :::
:::
