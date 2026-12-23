---
title: "How to create a documentation site from Markdown in under two minutes"
description: "Turn any folder of Markdown (.md) files into a static HTML documentation website with offline search, dark mode, and llms.txt using one command (npx @docmd/core dev)."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Getting Started", "Markdown", "Static Site"]
cover: "/assets/images/blog/create-documentation-from-markdown.webp"
backLabel: "Back to Blog"
---

If you already have a `README.md` or a folder of `.md` files and need a searchable documentation website, you do not need to learn React, configure Webpack, or maintain a complex theme. With Node.js 20+ installed, running `npx @docmd/core dev` inside your repository compiles your Markdown files into a local documentation site with sidebar navigation, dark mode, syntax highlighting, and offline full-text search immediately.

## 1. Preview your existing Markdown files with zero config

Open a terminal inside any repository containing Markdown files (`docs/`, `content/`, or even root `.md` files) and run:

```bash
npx @docmd/core dev
```

`docmd` scans your Markdown folder, extracts page titles from frontmatter or `# H1` headings, builds a nested sidebar from your folder structure, indexes every page with MiniSearch, and opens `http://127.0.0.1:3000`. Editing any `.md` file updates the preview live.

## 2. Organise a clean `docs/` folder

You can stay config-free indefinitely, or scaffold a starter layout and `docmd.config.json` when you want custom branding or sidebar ordering:

```bash
npx @docmd/core init
```

A maintainable starter documentation structure needs only four files:

::: filetree "Starter docs repository"
my-project/
  docs/
    index.md # Overview and one-command install
    quick-start.md # First working example
    configuration.md # Options and environment variables
    troubleshooting.md # Common errors and fixes
  **docmd.config.json**
:::

Use lowercase hyphenated filenames (`quick-start.md`) so URLs stay readable (`/quick-start/`), and add a short `title` and `description` in YAML frontmatter at the top of each page:

````markdown "docs/quick-start.md"
---
title: "Quick Start"
description: "Install my-tool and run your first command in 60 seconds."
---

Install the package with npm and run the CLI:

```bash
npm install my-tool
npx my-tool start
```
````

## 3. Add structured UI blocks without writing HTML

Standard Markdown handles headings, lists, tables, and fenced code blocks. When a page needs callouts, package-manager tabs, or step timelines, use `docmd`'s built-in containers directly inside `.md` files:

````markdown
::: callout tip "Node.js version"
This package requires Node.js 20 or newer.
::: /callout

::: code-group
```bash [npm]
npm install my-tool
```
```bash [pnpm]
pnpm add my-tool
```
:::
````

## 4. Build static HTML and check for broken links

When you are ready to publish, compile the production site and run the built-in diagnostic check:

```bash
npx @docmd/core build
npx @docmd/core doctor
```

`docmd build` writes pure static HTML, CSS, minimal vanilla JS (~9 KB gzipped), an offline search index (`search-index.json`), `sitemap.xml`, `llms.txt`, and an Open Knowledge Format bundle (`okf/`) into `./site/`. `docmd doctor` checks for broken internal links, missing images, invalid config keys, and static security issues before you deploy.

## 5. Deploy anywhere static files are served

Because `./site/` contains plain static files with no server runtime required, you can deploy it for free on GitHub Pages, Cloudflare Pages, Netlify, or Vercel, or serve it directly behind NGINX, Caddy, or Docker:

- **Cloudflare Pages / Netlify / Vercel**: set build command to `npx @docmd/core build` and output directory to `site`.
- **GitHub Pages**: add the official [GitHub Action](../deployment/github-action.md) to publish on every push to `main`.

## Next steps

- Follow the full [Quick Start guide](../getting-started/quick-start.md) and [Zero-Config defaults](../configuration/zero-config.md).
- Customise colours and typography in [Appearance & Branding](../theming/index.md).
- Expose your new docs directly to Cursor or Claude Code with [MCP Server](../reference/mcp-server.md).
