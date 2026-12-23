---
title: "Zero-Config Defaults"
description: "Run docmd without a configuration file: automatic Markdown folder discovery, generated sidebar navigation, H1 titles, offline search, and default theme settings."
type: concept
---

`docmd` runs out of the box on any directory containing Markdown files without a `docmd.config.json` file. Running `npx @docmd/core dev` or `npx @docmd/core build` automatically discovers your `.md` folder, builds nested sidebar navigation, generates offline MiniSearch search, emits `llms.txt` and OKF bundles, and caches incremental builds in `.docmd/`.

## Automatic discovery order

When no configuration file is present, `docmd` applies these heuristics automatically:

::: steps
1. **Source directory**: checks `docs/`, `src/docs/`, `documentation/`, `content/`, and falls back to the current directory (`.`).
2. **Versions and locales**: detects version directories (`v1`, `v09`) and two-letter locale folders (`en`, `de`, `es`, `zh`).
3. **Sidebar navigation**: builds a nested tree from your folder structure, converting filenames into readable titles (`getting-started.md` becomes `Getting Started`).
4. **Static root files**: detects `public/` (or `static/`) and copies root files such as `CNAME` or `robots.txt` directly into `site/`.
:::

## Recommended folder conventions

- **Hyphenated filenames**: use lowercase hyphenated names (`quick-start.md`) for clean URLs and readable sidebar labels.
- **Section indexes**: place an `index.md` inside each subfolder to serve as that section's landing page.
- **Static root assets**: put `CNAME`, `robots.txt`, or verification files inside `public/`.
- **Clean build output**: compiled files write to `./site/` and incremental cache writes to `./.docmd/` (both ignored by default).

## Default values reference

### Top-level defaults

| Property | Default | Description |
| :--- | :--- | :--- |
| `template` | `"default"` | Built-in Default UI v2 template (`@docmd/ui`). |
| `engine` | `"js"` | Pure Node.js execution engine (`@docmd/engine-js`). |
| `minify` | `true` | Minifies generated CSS, JS, and HTML output. |
| `autoTitleFromH1` | `true` | Extracts the first `# H1` when frontmatter `title` is omitted. |
| `autoNav` | `true` | Auto-generates sidebar navigation when `navigation` is omitted. |
| `copyCode` | `true` | Adds copy buttons to fenced code blocks. |
| `pageNavigation` | `true` | Renders previous/next page links at the bottom of doc pages. |
| `static` | Auto (`public/`) | Copies `public/` to site root; set `false` to disable. |

### Layout, theme, and footer defaults

| Property | Default | Description |
| :--- | :--- | :--- |
| `theme.palette` | `"default"` | Base template colour palette. |
| `theme.font` | `"default"` | Default UI typography preset (`default`, `editorial`, `geometric`, `mono`). |
| `theme.appearance` | `"system"` | Follows reader OS light/dark preference (`system`, `light`, `dark`). |
| `theme.codeHighlight` | `true` | Build-time syntax highlighting via `lite-hl`. |
| `layout.spa` | `true` | Client-side SPA navigation without full page reloads. |
| `layout.transitions` | `true` | GPU-composited `115ms` content fade on page transitions. |
| `layout.breadcrumbs` | `true` | Contextual breadcrumbs above page titles. |
| `layout.optionsMenu.position` | `"header"` | Places Search and Theme Switch in the top header. |
| `layout.footer.style` | `"minimal"` | Single-line footer with copyright, output links (`llms.txt`, `OKF`, `Sitemap`, `RSS`), and branding. |

### Opt-in features

These features emit zero client assets until configured:

| Property | Default | Guide |
| :--- | :--- | :--- |
| `cloud` | `{ projectId: "", assistant: false }` | [Cloud Relay](./cloud.md) |
| `cookie` | `null` | [Cookie Consent](./cookie-consent.md) |
| `layout.banners` | `null` | [Site Banner](./site-banner.md) |
| `layout.menubar` | `null` | [Menubar](./menubar.md) |
| `layout.focusMode` / `layout.print` | `false` | [Layout & UI](./layout-ui.md) |
| `plugins.search.semantic` | `false` | [Search Plugin](../plugins/search.md) |

## Scaffolding a config with init

Run `npx @docmd/core init` to generate a ready-to-edit `docmd.config.json` wired with `$schema`, `template`, `theme`, and a top-level `cloud` clause.

## Related

::: grids
    ::: grid
        ::: tile "General Configuration" url:"./index.md" icon:"settings" description:"Full reference for docmd.config.json and TypeScript defineConfig." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"./cloud.md" icon:"cloud" description:"Connect your static site to Cloud Relay for zero-backend AI." /:::
    :::
:::
