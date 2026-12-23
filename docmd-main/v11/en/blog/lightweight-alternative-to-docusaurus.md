---
title: "A lightweight alternative to Docusaurus without React or Webpack"
description: "Compare Docusaurus and docmd on build speed, client JavaScript size, dependency maintenance, search, and AI readiness, plus when Docusaurus is still the better choice."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Comparison", "Docusaurus", "Performance"]
cover: "/assets/images/blog/lightweight-alternative-to-docusaurus.webp"
backLabel: "Back to Blog"
---

Docusaurus is a strong choice when your documentation embeds interactive React application components from your product. For the majority of libraries, CLIs, and backend APIs whose documentation is Markdown, tables, code blocks, and OpenAPI specs, maintaining React, Webpack, and hundreds of megabytes of `node_modules` creates ongoing upgrade drag and ships a full SPA hydration bundle to every reader.

`docmd` is an open-source (MIT) static Markdown documentation compiler built for that exact gap: pure static HTML output, ~9 KB gzipped client JavaScript, zero frontend framework runtime, and built-in search, `llms.txt`, OKF bundles, and MCP support.

## Architectural differences at a glance

| Dimension | docmd v0.11 | Docusaurus v3 |
| :--- | :--- | :--- |
| **Output model** | Static HTML + CSS + ~9 KB gzipped vanilla JS | Pre-rendered HTML hydrated into a React SPA |
| **Zero-config start** | `npx @docmd/core dev` on any `.md` folder | Requires `create-docusaurus` scaffold & config |
| **Cold build (112-page docs)** | Sub-second (~0.72s) | Multi-second Webpack/Rspack compilation |
| **Incremental rebuild** | Milliseconds via `.docmd/` cache | Bundler HMR / rebuild |
| **Offline full-text search** | Built-in MiniSearch (zero backend) | Requires Algolia DocSearch or third-party plugin |
| **Offline semantic vector search** | Built-in opt-in (`docmd-search`, Int8 ONNX) | Not built-in |
| **AI outputs (`llms.txt`, OKF, MCP)** | Built-in by default | Community plugins |
| **Multi-repo workspaces** | Built-in root `workspace` manifest | Multi-instance plugin wiring |
| **Admonition compatibility** | Native `:::tip`, `:::warning`, `:::note`, `:::caution` | Native |

## Why removing React from static docs matters in practice

1. **Faster CI and contributor setup:** Contributors who only fix a typo in a `.md` file do not wait for a Webpack build graph or deal with React peer-dependency conflicts after a Node.js LTS upgrade.
2. **Instant first load and offline portability:** Static HTML pages work over slow mobile networks, inside corporate air-gapped intranets, and even over local `file://` URLs without hydration stalls.
3. **Predictable search and AI ingestion:** Every page compiles clean semantic HTML alongside `search-index.json`, `llms.txt`, and `llms-full.txt` in the same pass, so you do not glue four separate build steps together.

## When Docusaurus is still the right choice

Be honest about your requirements before switching. Stay with Docusaurus (or VitePress / Starlight) if:

- Your documentation pages import live, stateful React widgets directly from your main frontend monorepo.
- You rely heavily on custom React theme swizzling or deeply customised MDX JSX trees beyond standard interactive containers.

If 95% of your pages are Markdown guides, API tables, OpenAPI specs, tabs, callouts, diagrams, and code snippets, a static compiler removes an entire layer of maintenance without sacrificing design quality.

## Previewing a migration without touching files

You can test how your existing Docusaurus repository looks in `docmd` in under two minutes without overwriting your original setup:

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

`docmd migrate` converts `docusaurus.config.js`, `sidebars.js`, frontmatter, and versioned directories into `docmd.config.json` and `navigation.json`, while keeping your existing `:::note`, `:::tip`, `:::warning`, and `:::caution` blocks working out of the box.

## Further reading

- Step-by-step walkthrough: [Migrating a Docusaurus site to docmd in under 10 minutes](./migrating-from-docusaurus.md)
- Full side-by-side matrix: [Framework Comparison](../comparison.md)
- Automated 20-platform CLI: [Migration Guide](../migration/index.md)
