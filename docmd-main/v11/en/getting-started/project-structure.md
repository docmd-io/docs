---
title: "Project Structure"
description: "How docmd maps folders, Markdown files, static assets, and workspaces into clean URLs and navigation."
type: concept
---

`docmd` treats your filesystem as the source of truth. Folders become URL segments, Markdown files become clean routes without `.html` extensions, and shared assets resolve in a predictable cascade.

## Standard project layout

Running `npx @docmd/core init` creates a clean project layout separating Markdown content, static assets, configuration, and generated output:

::: filetree "Standard project"
my-docs/
  docs/ # Source Markdown pages (default src)
    index.md # Landing page -> /
    getting-started.md # Page -> /getting-started/
  public/ # Auto-detected static root files (CNAME, robots.txt)
  assets/ # Web assets mirrored to site/assets/
    css/ # Custom stylesheets
    js/ # Custom browser scripts
    images/ # Logos, diagrams, and covers
  **docmd.config.json** # Central configuration with $schema validation
  .docmd/ # Incremental build cache (gitignored)
  site/ # Production build output (gitignored)
  package.json
:::

::: callout info "Configuration file discovery" icon:settings
`docmd` looks for configuration in this order: `docmd.config.jsonc`, `docmd.config.json`, `docmd.config.ts`, `docmd.config.js`, `docmd.config.mjs`, and `config.js`. Use `docmd.config.json` or `docmd.config.ts` for schema validation and editor autocomplete.
:::

## Directory and URL mapping

Every Markdown file inside `src` compiles to a directory-style clean URL:

| Source file | Output URL | Purpose |
| :--- | :--- | :--- |
| `docs/index.md` | `/` | Root home page |
| `docs/api.md` | `/api/` | Top-level page |
| `docs/guides/setup.md` | `/guides/setup/` | Nested section page |
| `docs/guides/index.md` | `/guides/` | Section index page |

If a page omits `title` in its YAML frontmatter, `docmd` extracts the first `H1` heading automatically (controlled by `autoTitleFromH1`, enabled by default).

## Multi-project workspace layout

To publish multiple documentation projects (such as a core product, SDKs, and template demos) under one domain and one `site/` build, place a root `docmd.config.json` above your project directories:

::: filetree "Workspace monorepo"
my-docs-hub/
  **docmd.config.json** # Root workspace config and shared defaults
  assets/ # Shared assets inherited by all projects
    css/
    images/
  main-docs/ # Root project (prefix: "/")
    docmd.config.json # Project-level overrides
    index.md
  sdk-docs/ # Secondary project (prefix: "/sdk")
    docmd.config.json # Project-level overrides
    index.md
  site/ # Single consolidated output (/ and /sdk/)
:::

### Workspace inheritance rules

- **Cascading configuration**: Root keys such as `template`, `cloud`, `layout.banners`, and `plugins` act as defaults. Each sub-project overrides only what it needs.
- **Asset priority**: Shared files in root `assets/` are available everywhere. A project's local `assets/` file with the same path wins on collision.
- **Consolidated output**: One `docmd build` compiles all projects into `./site/` with unified navigation switching and no reverse-proxy routing.

## Related

::: grids
    ::: grid
        ::: tile "Workspaces Configuration" url:"../configuration/workspaces.md" icon:"layers" description:"Configure project groups, hidden demos, and the project switcher." /:::
    :::
    ::: grid
        ::: tile "Assets Management" url:"../theming/assets-management.md" icon:"image" description:"Manage public/ root files, mirrored assets, and static paths." /:::
    :::
    ::: grid
        ::: tile "Frontmatter" url:"../content/frontmatter.md" icon:"file-text" description:"Control page titles, layouts, metadata, and visibility." /:::
    :::
:::
