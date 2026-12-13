---
title: "Disenos"
description: "Elige la estructura adecuada por documento mediante la clave layout del frontmatter."
---

Every Markdown page in `docmd` can declare its shell with a single frontmatter key: `layout`.

```yaml
---
title: "Release Engineering"
layout: article
---
```

## Built-in Layouts

| Layout | Aliases | Sidebar | TOC | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `doc` | `default` | Shown | Shown | Standard technical documentation pages. |
| `reference` | `api` | Shown | Hidden | Wide two-column OpenAPI and SDK reference pages. |
| `article` | `blog`, `post` | Hidden | Hidden | Editorial articles, engineering blogs, and release essays. |
| `landing` | `page`, `full` | Hidden | Hidden | Full-width product landing pages and blog indexes with header and footer intact. |
| `blank` | `raw`, `noStyle: true` | Hidden | Hidden | Chrome-free raw HTML, Tailwind, or custom web apps. |

## Per-Page Frontmatter Controls

Fine-tune chrome per document regardless of layout:

| Key | Default | Description |
| :--- | :--- | :--- |
| `sidebar` | Layout default | Force left sidebar on (`true`) or off (`false`). |
| `toc` | Layout default | Force right Table of Contents on (`true`) or off (`false`). |
| `pageNavigation` | `false` on `landing`, site default elsewhere | Show or hide Previous / Next footer links (`prevNext` alias). |
| `copyWidgets` | `false` on `landing`, site default elsewhere | Show or hide Copy / Export / Ask AI page action buttons (`pageActions` alias). |
| `footerActions` | `false` on `landing`, `true` elsewhere | Show or hide Git last-updated & Edit link bar (`git` alias). |
| `articleList` | `true` on `article` | Show or hide the borderless left blog-post list rail. |
| `share` | `true` on `article` | Show or hide the sticky right social-share rail. |

## Explicit Per-Page Overrides

Any layout respects explicit `sidebar` and `toc` frontmatter overrides when you want a hybrid shell:

```yaml
---
title: "Long-Form Architecture Post"
layout: article
toc: true
sidebar: false
---
```

::: grids 2
::: tile "Diseno de Referencia API" url:"/layouts/reference" icon:"terminal"
Wide 2-column API pages with OpenAPI Console and HTTP method nav badges.
:::
::: tile "Diseno de Articulo y Blog" url:"/layouts/article" icon:"newspaper"
Focused reading width with author, tags, cover banner, and auto reading time.
:::
::: tile "Diseno Landing Page" url:"/layouts/landing" icon:"layout-dashboard"
Full-width canvas keeping site header, search, theme switch, and footer intact.
:::
::: tile "Paginas en Blanco (Sin estilo)" url:"/layouts/blank" icon:"file-code"
Zero default chrome for custom HTML, landing pages, or embedded apps.
:::
:::
