---
title: "CLI Commands"
description: "Complete reference for all 14 docmd CLI commands, global options, build cache flags, diagnostics, and Agent Skills management."
type: reference
---

Run `docmd` via `npx @docmd/core <command>` (or `docmd <command>` when installed locally or globally). All 14 commands share a consistent set of global flags and auto-discover `docmd.config.jsonc`, `docmd.config.json`, `docmd.config.ts`, or `docmd.config.js`.

## Command summary

| Command | Purpose |
| :--- | :--- |
| `init` | Scaffold a new v0.11 documentation project |
| `dev` | Start local hot-reload development server |
| `build` | Compile static production output to `./site/` |
| `serve` | Build once and serve production HTTP + optional `/mcp` & actions |
| `live` | Launch or export the browser Live Editor studio |
| `doctor` | Audit configs, links, engines, plugins, and static security (`lite-audit`) |
| `skills` | Install, update, inspect, or remove AI Agent Skills (`@docmd/skills`) |
| `validate` | Validate Markdown files, relative links, and `src` references |
| `migrate` | Migrate from 20 platforms or upgrade legacy configs (`--upgrade`) |
| `deploy` | Generate hosting configs (Cloudflare, GitHub Pages, Vercel, Netlify, Docker, NGINX, Caddy) |
| `add` / `remove` | Install or remove official `@docmd/plugin-*` and `@docmd/template-*` packages |
| `mcp` | Start the local stdio Model Context Protocol (MCP) server |
| `stop` | Terminate running background `docmd dev` or `docmd serve` processes |

## Global options

| Flag | Description |
| :--- | :--- |
| `-c, --config <path>` | Path to config file (auto-discovered when omitted) |
| `--cwd <dir>` | Run command in a specific working directory |
| `--strict` | Treat warnings and validation concerns as fatal exit errors |
| `-V, --verbose` | Print detailed build, engine, and installer diagnostics |
| `--json` | Emit machine-readable JSON output (`doctor`, `validate`) |
| `-v, --version` | Print active `@docmd/core` version |
| `-h, --help` | Print command help |

## Initialise a project

```bash
npx @docmd/core init [-y | --yes] [--force]
```

Creates `docmd.config.json` (with `$schema`, `template`, `theme`, and top-level `cloud`), `docs/index.md`, `.gitignore`, and `package.json` scripts. Pass `-y` to accept defaults non-interactively or `--force` to overwrite existing files.

## Development server

```bash
npx @docmd/core dev [-p, --port 3000] [--host 127.0.0.1] [--no-open] [--strict]
```

Builds your site (or workspace), watches files for incremental rebuilds, opens a browser preview, and automatically advances ports if `3000` is occupied.

## Production build

```bash
npx @docmd/core build [--offline] [--no-cache] [--force] [--strict]
```

Compiles optimised HTML, CSS, JS, search indexes, `llms.txt`, `sitemap.xml`, RSS feeds, and OKF bundles into `./site/`. Uses incremental `.docmd/` caching automatically; pass `--no-cache` or `--force` for a clean cold rebuild, or `--offline` to bundle local Mermaid/assets with no external CDN calls.

## Production server

```bash
npx @docmd/core serve [-p, --port 3000] [--host 127.0.0.1]
```

Builds once for production and serves static files with `/healthz`, optional WebSocket plugin actions (`threads`), and optional HTTP MCP endpoints. See [Production Server](../deployment/docmd-serve.md).

## Live editor

```bash
npx @docmd/core live [--build-only]
```

Auto-installs `@docmd/live` on demand and launches the split-pane browser Live Editor. Pass `--build-only` to emit a static standalone Live Editor bundle for hosting. See [Live Editor](./live-api.md).

## Doctor and security audit

```bash
npx @docmd/core doctor [--fix] [--json]
```

Runs workspace-aware diagnostics across config schemas, internal links, heading anchors, local assets, engines, plugins, and built-in `lite-audit` static security and privacy checks. See [Doctor & Security Audit](./doctor.md).

## Agent skills

```bash
npx @docmd/core skills [install | update | status | remove] [--global] [--dev] [--all] [--target <dir>]
```

Installs or syncs `@docmd/skills` (`docmd-skills`, `docmd-writer`, `docmd-dev`) into `.agents/skills`, `.cursor/skills`, `.claude/skills`, `.github/skills`, `.gemini/skills`, or `.windsurf/skills`. See [Agent Skills](./skills.md).

## Validate content

```bash
npx @docmd/core validate [--strict] [--json]
```

Checks Markdown frontmatter, relative links, heading anchors, and container `src` file references without running a full site build.

## Migrate and upgrade

```bash
npx @docmd/core migrate [--auto | --from <platform> | --upgrade] [--dry-run]
```

Migrates documentation from 20 platforms (`--docusaurus`, `--mkdocs`, `--vitepress`, `--starlight`, `--mintlify`, `--gitbook`, `--nextra`, `--fumadocs`, and 12 more) or upgrades legacy `docmd` configs (`--upgrade`). See [Migration Guide](../migration/index.md).

## Generate deployment configs

```bash
npx @docmd/core deploy [--cloudflare | --github-pages | --vercel | --netlify | --docker | --nginx | --caddy] [--force]
```

Generates ready-to-use deployment manifests, CI workflows (including `.docmd` and semantic model caches), and edge redirects. See [Deployer](../deployment/deployer.md).

## Manage plugins and templates

```bash
npx @docmd/core add <name>
npx @docmd/core remove <name>
```

Installs or removes official `@docmd/plugin-*` and `@docmd/template-*` packages and updates `docmd.config.json` automatically.

## MCP server

```bash
npx @docmd/core mcp
```

Runs a local Model Context Protocol server over stdio so IDEs and AI assistants can search, read, and validate your documentation directly. See [MCP Server](./mcp-server.md).

## Stop background servers

```bash
npx @docmd/core stop [-p, --port <number>] [--force]
```

Stops lingering `docmd dev` or `docmd serve` processes cleanly.

## Related

::: grids
    ::: grid
        ::: tile "Doctor & Security Audit" url:"./doctor.md" icon:"shield-check" description:"Deep guide to docmd doctor checks and lite-audit security rules." /:::
    :::
    ::: grid
        ::: tile "Agent Skills" url:"./skills.md" icon:"bot" description:"Install official docmd skills for Cursor, Claude, Copilot, and Antigravity." /:::
    :::
    ::: grid
        ::: tile "Build & Workspace API" url:"../api/build.md" icon:"code-2" description:"Invoke docmd builds programmatically from Node.js scripts." /:::
    :::
:::
