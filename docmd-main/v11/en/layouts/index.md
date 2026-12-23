---
title: "Page Layouts"
description: "Switch any Markdown page between doc, article, landing, API reference, and blank layouts via frontmatter across all docmd templates."
type: concept
---

Every `docmd` template (`default`, `classic`, and `summer`) supports five built-in page layouts controlled via YAML frontmatter `layout`. Mix documentation pages, editorial blog articles, wide API references, marketing landings, and custom HTML canvases in the same project.

![Modular page layout composition illustration](/assets/images/docs/layouts-system.webp){.size-large .align-centre}

## Built-in layouts

| Layout | Aliases | Sidebar | Right TOC | Ideal use |
| :--- | :--- | :---: | :---: | :--- |
| `doc` *(default)* | - | Shown | Shown | Standard technical guides and references |
| `reference` | `api`, `api-reference` | Shown | Hidden | Wide OpenAPI consoles, SDK references, dense parameter tables |
| `article` | `blog`, `post` | Hidden (recent-posts rail) | Hidden (share rail) | Blog articles, changelogs, deep-dive engineering posts |
| `landing` | `page`, `full` | Hidden | Hidden | Product homepages, blog indexes, showcase grids |
| `blank` | `raw`, `none`, `no-style`, `noStyle: true` | Hidden | Hidden | Chrome-free custom HTML/CSS pages with optional `components:` opt-in |

## Explicit per-page overrides

Every layout sets sensible chrome defaults, and you can override individual elements in frontmatter:

```yaml
---
title: "Custom Guide"
layout: article
sidebar: true
toc: true
share: false
pageNavigation: false
---
```

Supported chrome overrides: `sidebar`, `toc`, `pageNavigation` (`prevNext`), `copyWidgets` (`pageActions`), `footerActions` (`git`), `articleList`, and `share`.

## Explore layouts

::: grids
    ::: grid
        ::: tile "API Reference Layout" url:"./reference.md" icon:"terminal" badge:"GET" description:"Wide two-column canvas with automatic OpenAPI detection and HTTP method nav badges." /:::
    :::
    ::: grid
        ::: tile "Articles & Blog" url:"./article.md" icon:"newspaper" description:"Editorial reading column, global blog config, RSS 2.0 feeds, and article metadata." /:::
    :::
    ::: grid
        ::: tile "Landing Pages" url:"./landing.md" icon:"layout-dashboard" description:"Full-width marketing and showcase pages with site header and footer intact." /:::
    :::
    ::: grid
        ::: tile "Blank (No-Style)" url:"./blank.md" icon:"file-code" description:"Zero-chrome HTML canvas with granular component opt-in and data-i18n string mode." /:::
    :::
:::
