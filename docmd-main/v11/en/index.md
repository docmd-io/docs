---
title: "Documentation for docmd - Open-Source Markdown Compiler"
description: "Open-source Markdown compiler generating static HTML docs, offline keyword and vector search, llms.txt, OKF bundles, and a local MCP server in one command."
keywords: ["markdown documentation generator", "static documentation site", "llms.txt generator", "mcp server docs", "offline docs search", "docmd"]
titleAppend: false
type: landing
---

![docmd documentation compiler](/assets/images/docs/docmd-hero.webp){.size-large .align-centre}

# docmd

`docmd` is an open-source (MIT) Markdown documentation compiler for Node.js 20+. Point it at any folder of `.md` files with `npx @docmd/core dev` to generate a fast static HTML documentation site (zero React or Vue runtime), offline keyword and vector search, `llms.txt`, Open Knowledge Format (OKF) bundles, and a local IDE MCP server from one source.

::: button "Quick Start" url:"./getting-started/quick-start.md" icon:"rocket" /::: ::: button "API Reference" url:"./api/index.md" icon:"code-2" /::: ::: button "GitHub" url:"https://github.com/docmd-io/docmd" color:"#24292e" icon:"github" /:::

## Start in one command

Run `docmd` in any directory containing Markdown files. The compiler detects your pages, builds sidebar navigation, and indexes search automatically.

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

## Or let your AI coding agent set it up

Load official `docmd` skills and launch your agent in one command (works even before installing `@docmd/core`):

```bash
npx docmd-skills --claude
```

Predefined agent flags (or run `npx docmd-skills` for any other agent):

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

See the [Agent Skills guide](./reference/skills.md) for custom starting prompts, `--raw`, global installs, and MCP setup.

## Core capabilities

Every essential documentation capability ships built in. Add plugins or switch execution engines only when your project needs them.

::: grids
    ::: grid
        ::: tile "Zero-Config & Engines" url:"./engines/index.md" icon:"rocket" description:"Start in one command with incremental .docmd/ caching, SPA navigation, and JavaScript, Rust, or Python execution engines." /:::
    :::
    ::: grid
        ::: tile "Layouts & Built-in Blog" url:"./layouts/index.md" icon:"layout-template" description:"Switch per page between doc, article, landing, API reference, and blank layouts with automatic RSS 2.0 feeds." /:::
    :::
    ::: grid
        ::: tile "Offline & Semantic Search" url:"./plugins/search.md" icon:"search" description:"Client-side MiniSearch full-text search by default, plus optional Int8 local vector search with Arctic-XS and Granite Multilingual." /:::
    :::
    ::: grid
        ::: tile "AI Assistant, MCP & OKF" url:"./configuration/cloud.md" icon:"sparkles" description:"Grounded RAG chat via Cloud Relay or BYOK, plus automatic llms.txt, Open Knowledge Format graphs, Agent Skills, and local MCP." /:::
    :::
    ::: grid
        ::: tile "Workspaces, Versions & i18n" url:"./configuration/workspaces.md" icon:"layers" description:"Compile multiple repositories, releases, and languages into one unified build with shared assets and graceful fallbacks." /:::
    :::
    ::: grid
        ::: tile "Doctor, Security & APIs" url:"./reference/doctor.md" icon:"shield-check" description:"Built-in lite-audit security and link checks alongside typed Plugin, Template, Node, and Browser SDKs." /:::
    :::
:::

## Next steps

::: grids
    ::: grid
        ::: tile "Quick Start" url:"./getting-started/quick-start.md" icon:"play" description:"Run your first local preview and production build in under a minute." /:::
    :::
    ::: grid
        ::: tile "Explore Containers" url:"./content/containers/index.md" icon:"blocks" description:"Use callouts, synced code groups, diffs, filetrees, API parameters, and inline icons directly in Markdown." /:::
    :::
    ::: grid
        ::: tile "Browse Templates" url:"./theming/templates.md" icon:"palette" description:"Compare Default, Classic, and Summer templates with curated colour palettes and typography presets." /:::
    :::
:::
