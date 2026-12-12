---
title: "Frontmatter Reference"
description: "Configure page-level metadata, search indexing, layout overrides, and component controls in docmd."
---

Frontmatter enables page-level configuration overrides. Declare YAML metadata at the absolute top of your Markdown files between triple-dash delimiters (`---`).

## Core Metadata Properties

| Key | Type | Description |
| :--- | :--- | :--- |
| `title` | `String` | **Recommended.** Sets the HTML `<title>` tag and primary page header. |
| `description` | `String` | Sets the meta description for SEO, search engines, `llms.txt`, and OKF manifests. |
| `keywords` | `Array \| String` | Search keywords injected into `<meta name="keywords">` and extracted as tags for OKF bundles. |
| `tags` | `Array \| String` | Concept tags for Open Knowledge Format (`/okf/`) manifests and knowledge graphs. |

::: callout tip "Metadata Best Practices" icon:sparkles
Providing an explicit `title` and `description` in frontmatter ensures search engines and AI context generators index your documentation accurately.
:::

## Indexing & Visibility Controls

| Key | Type | Description |
| :--- | :--- | :--- |
| `noindex` | `Boolean` | When `true`, excludes the page from search indexing, sitemap generation, and AI bundles. |
| `okf` | `Boolean` | Set to `false` to exclude the document exclusively from OKF bundle generation (`/okf/`). |
| `llms` | `Boolean` | Set to `false` to exclude the document from compiled AI context files (`llms.txt`). |
| `type` | `String` | Explicit concept type classification for OKF bundles (e.g. `guide`, `api`, `concept`). |
| `hideTitle` | `Boolean` | When `true`, hides the main title from the page header area. |
| `bodyClass` | `String` | Appends custom CSS classes to the top-level `<body>` element. |

## Layout & Viewport Configuration

| Key | Type | Description |
| :--- | :--- | :--- |
| `layout` | `String` | `"default"` (standard 3-column doc), `"full"` (expanded content width without TOC), or `"reference"` / `"api"` (wide 2-column API reference canvas without the narrow right TOC rail; also auto-detected on pages containing `::: openapi`). |
| `toc` | `Boolean` | Set to `false` to disable the right-hand Table of Contents sidebar. |
| `noStyle` | `Boolean` | Disables standard UI chrome (Sidebar, Header, Footer) for bespoke HTML pages. |
| `titleSeparator` | `String` | Custom title delimiter for this page (e.g. `"-"`, `"|"`). Single spaces are added automatically. |
| `titleAppend` | `Boolean` | Set to `false` to prevent appending the global site title to the HTML `<title>` and social cards. |
| `headingIds` | `String` | Per-page heading anchor ID style: `"github"` (flat GitHub-compatible slug IDs) or `"nested"` (contextual hierarchical IDs). Overrides the global `markdown.headingIds` config. |

### Component Fine-Grained Controls (`noStyle`)

When `noStyle: true` is active, specify individual UI components to preserve:

```yaml
---
noStyle: true
components:
  meta: true      # Injects SEO metadata
  favicon: true   # Injects site favicon
  css: true       # Injects docmd-main.css
  theme: true     # Injects theme-specific styling
  highlight: true # Injects syntax highlighting
  scripts: true   # Injects the SPA router logic
  sidebar: true   # Injects the navigation sidebar
  footer: true    # Injects the site footer
---
```

## Plugin & SEO Overrides

| Key | Type | Description |
| :--- | :--- | :--- |
| `image` | `String` | URL for social sharing preview cards (`og:image`). |
| `aiBots` | `Boolean` | Set to `false` to prevent AI crawlers from scraping the page. |
| `canonicalUrl` | `String \| Boolean` | Custom canonical URL for SEO indexing, or `false` to suppress the canonical tag. |
| `ldJson` | `Object \| Array` | Custom Schema.org JSON-LD structured data payload injected into the page `<head>`. |
| `seo` | `Object` | Nested SEO configuration overrides (`titleSeparator`, `titleAppend`, `breadcrumbs`, `ldJson`, etc.). |