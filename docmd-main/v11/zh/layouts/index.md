---
title: "页面布局"
description: "通过 frontmatter 中的 layout 字段为每个页面选择合适的展示外壳。"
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
::: tile "API 参考布局" url:"/layouts/reference" icon:"terminal"
Wide 2-column API pages with OpenAPI Console and HTTP method nav badges.
:::
::: tile "文章与博客布局" url:"/layouts/article" icon:"newspaper"
Focused reading width with author, tags, cover banner, and auto reading time.
:::
::: tile "落地页布局" url:"/layouts/landing" icon:"layout-dashboard"
Full-width canvas keeping site header, search, theme switch, and footer intact.
:::
::: tile "空白页 (无默认样式)" url:"/layouts/blank" icon:"file-code"
Zero default chrome for custom HTML, landing pages, or embedded apps.
:::
:::
