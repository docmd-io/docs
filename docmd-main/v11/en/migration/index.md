---
title: "Migration Guide"
description: "Migrate documentation from Docusaurus, MkDocs, VitePress, Starlight, Mintlify, GitBook, and 14 other tools to docmd with npx @docmd/core migrate --auto."
type: guide
---

Migrate an existing documentation site from **Docusaurus, MkDocs, VitePress, Astro Starlight, Mintlify, GitBook, ReadMe, Sphinx, Docsify, Nextra, Hugo, Jekyll, or 8 other platforms** to `docmd` with a single command: `npx @docmd/core migrate --auto`. Add `--dry-run` to preview every planned config, sidebar, and frontmatter change before touching any files; VitePress and Docusaurus admonition aliases (`:::tip`, `:::warning`, `:::note`) work natively without rewriting Markdown.

![Documentation migration illustration](/assets/images/docs/migration-overview.webp){.size-large .align-centre}

## Automatic migration command

Run `migrate --auto` inside your existing documentation repository (add `--dry-run` first to preview every planned change without writing files):

::: code-group
```bash [Auto-detect]
npx @docmd/core migrate --auto
```
```bash [Dry run preview]
npx @docmd/core migrate --auto --dry-run
```
```bash [Explicit platform]
npx @docmd/core migrate --from docusaurus
# or shorthand flag:
npx @docmd/core migrate --docusaurus
```
```bash [Upgrade older docmd config]
npx @docmd/core migrate --upgrade
```
:::

## What migrates automatically

- **Configuration**: Extracts site title, base URL, logo, favicon, theme appearance, and social/repository links into `docmd.config.json`.
- **Navigation tree**: Converts platform sidebars (`sidebars.js`, `mkdocs.yml`, `.vitepress/config.ts`, `mint.json`, `SUMMARY.md`, `_sidebar.md`) into `navigation.json`.
- **Markdown and frontmatter**: Normalises frontmatter keys, preserves relative links, and maps common admonitions (`:::note`, `:::tip`, `:::warning`, `:::danger`, `:::details`) directly to native `docmd` containers.
- **Locales and versions**: Detects multi-language folders and versioned documentation directories where present.

## Supported platforms

### React and MDX frameworks

| Platform | CLI flag | Source config detected | Typical manual follow-up |
| :--- | :--- | :--- | :--- |
| **Docusaurus** | `--docusaurus` | `docusaurus.config.*`, `sidebars.*` | Native MDX `<Tabs>` / `<Callout>` work via `@docmd/plugin-mdx`; replace custom React widgets |
| **Mintlify** | `--mintlify` | `mint.json` / `docs.json` | Map `<ParamField>` / `<ResponseField>` to `::: param` and OpenAPI specs to `::: openapi` |
| **Nextra** | `--nextra` | `theme.config.*`, `_meta.json` | Built-in `<Callout>`, `<Cards>`, `<Steps>`, `<Tabs>` work out of the box via `@docmd/plugin-mdx` |
| **Fumadocs** | `--fumadocs` | `meta.json`, `source.config.*` | Replace Next.js App Router layouts with `layout: doc` / `landing` / `reference` |
| **Vocs** | `--vocs` | `vocs.config.*` | Verify custom React imports and code-group labels |
| **GitBook** | `--gitbook` | `SUMMARY.md`, `.gitbook.yaml` | Convert `{% hint %}` / `{% tabs %}` Liquid blocks to `::: callout` and `::: tabs` |

### Vue and Vite generators

| Platform | CLI flag | Source config detected | Typical manual follow-up |
| :--- | :--- | :--- | :--- |
| **VitePress** | `--vitepress` | `.vitepress/config.*` | Admonitions (`::: tip`, `::: details`) work natively; replace custom Vue `<script setup>` blocks |
| **VuePress** | `--vuepress` | `.vuepress/config.*` | Replace legacy Vue components with native containers or `::: playground` |
| **Rspress** | `--rspress` | `rspress.config.*`, `_meta.json` | Verify custom MDX components and code-group syntax |
| **Docus** | `--docus` | `app.config.*`, `content/` | Convert Nuxt MDC `::alert` blocks to `::: callout` |

### Astro, Go, Ruby, and Rust generators

| Platform | CLI flag | Source config detected | Typical manual follow-up |
| :--- | :--- | :--- | :--- |
| **Astro Starlight** | `--starlight` | `astro.config.*` | Admonitions (`:::note`, `:::caution`) work natively; replace `<Aside>` / `<CardGrid>` or map via `@docmd/plugin-mdx` |
| **Hugo** | `--hugo` | `hugo.toml` / `config.yaml` | Convert Go shortcodes (`{{< notice >}}`) to `::: callout` or `::: tabs` |
| **Jekyll** | `--jekyll` | `_config.yml` | Replace Liquid `{% include %}` tags with standard Markdown or variables |
| **mdBook** | `--mdbook` | `book.toml`, `src/SUMMARY.md` | Check `{{#include ...}}` directives (use `::: playground src="..."` or `::: diff before="..."`) |
| **Docsify** | `--docsify` | `index.html`, `_sidebar.md` | Remove client-side runtime script tags; routes compile to static HTML |

### Python, API, and wiki platforms

| Platform | CLI flag | Source config detected | Typical manual follow-up |
| :--- | :--- | :--- | :--- |
| **MkDocs** | `--mkdocs` | `mkdocs.yml` | Convert Python-Markdown `!!! note` and `=== "Tab"` blocks to `::: callout` and `::: tabs` |
| **ReadMe** | `--readme` | OpenAPI + Markdown exports | Pair `::: openapi` with `layout: reference` for interactive API consoles |
| **Fern** | `--fern` | `docs.yml` | Connect OpenAPI specs with `::: openapi` and `::: param` containers |
| **Redocly** | `--redocly` | `redocly.yaml`, `sidebars.yaml` | Embed specs directly with `::: openapi ./spec.yaml /:::` |
| **GitHub Wiki** | `--github-wiki` | `_Sidebar.md`, `Home.md` | Rename `[[Wiki Links]]` to standard relative Markdown links |

## Preview and verify after migrating

Run a local build and health audit immediately after migrating to catch any broken links, unmigrated shortcodes, or missing assets:

```bash
npx @docmd/core dev
npx @docmd/core build && npx @docmd/core doctor
```

::: callout tip "Upgrading from older docmd releases" icon:sparkles
Run `npx @docmd/core migrate --upgrade` inside an existing `docmd` project to rewrite legacy keys (`siteTitle`, `theme.name`, `noStyle`, `projects`) into the current v0.11 schema automatically.
:::

## Related

::: grids
    ::: grid
        ::: tile "Migrating from Docusaurus (Blog)" url:"../blog/migrating-from-docusaurus.md" icon:"newspaper" description:"Full walkthrough of moving a production Docusaurus site to docmd in under 10 minutes." /:::
    :::
    ::: grid
        ::: tile "Doctor & Security Audit" url:"../reference/doctor.md" icon:"shield-check" description:"Audit broken links, config keys, and output hygiene after migrating." /:::
    :::
    ::: grid
        ::: tile "MDX Components" url:"../content/mdx.md" icon:"component" description:"Keep existing <Callout>, <Card>, <Tabs>, and <Steps> JSX tags working." /:::
    :::
:::
