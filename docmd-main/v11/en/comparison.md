---
title: "Framework Comparison"
description: "Compare docmd v0.11 against Docusaurus, VitePress, MkDocs Material, Astro Starlight, and Mintlify on runtime size, build speed, offline search, and AI readiness."
type: reference
---

`docmd` is an open-source (MIT) Markdown documentation compiler that outputs pure static HTML, CSS, and ~9 KB gzipped vanilla JavaScript without bundling React, Vue, or a frontend SPA runtime. On a 112-page site, `docmd` v0.11 cold-builds in under a second and runs incremental rebuilds in milliseconds via its `.docmd/` cache. This fact-sheet compares `docmd` against Docusaurus, VitePress, MkDocs Material, Astro Starlight, and Mintlify so you can pick the right tool for your repository.

## Architecture and runtime footprint

Unlike React- or Vue-hydrated documentation tools, `docmd` ships pre-rendered HTML with lightweight progressive enhancement (SPA transitions, keyboard shortcuts, and lazy-loaded search).

| Metric | docmd v0.11 | VitePress | MkDocs Material | Astro Starlight | Docusaurus |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Runtime** | Node.js 20+ (optional Rust / Python engines) | Node.js + Vite + Vue | Python + pip | Node.js + Astro | Node.js + React + Webpack |
| **Zero-config start** | `npx @docmd/core dev` | Requires scaffold | Requires `mkdocs.yml` | Requires scaffold | Requires scaffold |
| **Client JS strategy** | Vanilla JS, lazy search & Mermaid | Vue SPA hydration | Vanilla JS | Islands (zero JS default) | Full React SPA hydration |
| **Incremental build cache** | Built-in (`.docmd/`) | Vite cache | Plugin | Astro cache | Webpack cache |

## Built-in capabilities matrix

| Capability | docmd | Docusaurus | VitePress | MkDocs Material | Starlight | Mintlify |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Offline keyword search** | Built-in | Plugin / Algolia | Built-in | Built-in | Pagefind | Hosted |
| **Offline semantic vector search** | Built-in (opt-in) | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | Hosted |
| **AI outputs (`llms.txt`, OKF, MCP)** | Built-in | Plugins | Plugins | Plugins | Plugins | Partial |
| **Built-in AI assistant (BYOK / Cloud)** | Built-in (opt-in) | Third-party | Third-party | Third-party | Third-party | Hosted (paid) |
| **Multi-project workspaces** | Built-in | Plugin | ::: icon x color:danger /::: | Plugin | ::: icon x color:danger /::: | Hosted |
| **Versioning + i18n with graceful fallback** | Built-in | Built-in (404 on missing locale) | Partial (404 on missing locale) | External (`mike`) | i18n built-in (no versioning) | Hosted |
| **OpenAPI renderer + Try It console** | Built-in | Plugin | Plugin | Plugin | Plugin | Built-in |
| **Built-in blog & RSS 2.0 feed** | Built-in | Built-in | Custom | Built-in (Insiders) | Plugin | Custom |
| **Static security & link auditor (`doctor`)** | Built-in (`lite-audit`) | Broken links only | Broken links only | Strict mode | Broken links only | Hosted |
| **Self-hostable open source (MIT)** | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | Proprietary |

## When to choose docmd

Choose `docmd` when you want:

- **One compiler for human and AI outputs**: HTML docs, offline search, `llms.txt`, OKF concept graphs, Agent Skills, and a local MCP server generated from one Markdown folder.
- **No frontend framework maintenance**: no React, Vue, or bundler upgrades required to maintain technical docs.
- **Multi-project workspaces with versions and i18n**: combine multiple repositories or libraries into one `site/` build with automatic default-locale fallbacks.
- **Self-hosted control with optional BYOK AI**: deploy static HTML anywhere and add Cloud Relay or self-hosted AI without locking into a paid hosting tier.

Choose a framework-based generator (such as Docusaurus, VitePress, or Starlight) if your documentation pages heavily embed complex, stateful React, Vue, or Svelte application components from your main product codebase.

## Related

::: grids
    ::: grid
        ::: tile "Migration Guide" url:"./migration/index.md" icon:"arrow-right-left" description:"Move from Docusaurus, MkDocs, VitePress, Starlight, and 16 other tools with one CLI command." /:::
    :::
    ::: grid
        ::: tile "Migrating from Docusaurus" url:"./blog/migrating-from-docusaurus.md" icon:"newspaper" description:"Step-by-step walkthrough of moving a production Docusaurus site to docmd." /:::
    :::
    ::: grid
        ::: tile "Release Notes (v0.11.0)" url:"./release-notes/0-11-0.md" icon:"package-check" description:"See measured build speed and payload improvements in v0.11." /:::
    :::
:::
