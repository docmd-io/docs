---
title: "Icons"
description: "Overview of the docmd icon system: built-in Lucide SVG icons, inline ::: icon containers, sidebar navigation icons, and Iconify integration."
type: concept
---

`docmd` bundles the full **Lucide** icon set natively as zero-dependency inline SVGs, and supports 200,000+ additional icons through `@docmd/plugin-iconify`. Icons inherit current text colour automatically and require no external icon font downloads.

## Where you can use icons

| Surface | Example | Reference |
| :--- | :--- | :--- |
| **Sidebar navigation** | `{ "title": "Search", "path": "/plugins/search", "icon": "search" }` | [Navigation](../configuration/navigation.md) |
| **Top menubar** | `{ "icon": "github", "url": "...", "ariaLabel": "GitHub" }` | [Menubar](../configuration/menubar.md) |
| **Inline & block Markdown** | `::: icon check color:success /:::` | [Icons Container](../content/containers/icons.md) |
| **Containers & banners** | `::: callout tip "Note" icon:"sparkles"`, `banners.top.icon` | [Containers](../content/containers/index.md) |
| **Iconify collections** | `iconify:mdi:rocket-launch`, `iconify:solar:sparkles-bold-duotone` | [Iconify Plugin](../plugins/iconify.md) |

## Built-in Lucide icons

Pass any kebab-case icon name from [lucide.dev/icons](https://lucide.dev/icons) wherever an `icon` option is accepted:

```json "navigation.json"
[
  { "title": "Getting Started", "path": "/getting-started/quick-start", "icon": "rocket" },
  { "title": "API Reference", "path": "/api/", "icon": "code-2" }
]
```

## Inline icons in Markdown and banners

Use the self-closing `::: icon` container to embed Lucide or Iconify icons directly inside sentences, table cells, headings, or site banners:

```markdown
Build verified ::: icon check-circle color:success /::: with zero warnings.
```

See the [Icons Container](../content/containers/icons.md) for sizing (`xs` to `xl`), colours, links, and stroke weights.

## Extended Iconify icon sets

To access Material Design, Tabler, Phosphor, Solar, Heroicons, or brand logos (`simple-icons`), enable `@docmd/plugin-iconify` in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {}
  }
}
```

Then prefix any icon name with `iconify:<collection>:<name>` (icons are cached automatically in `.docmd/cache/icons/`).

## Related

::: grids
    ::: grid
        ::: tile "Icons Container" url:"../content/containers/icons.md" icon:"sparkles" description:"Full syntax and live examples for inline and block ::: icon usage." /:::
    :::
    ::: grid
        ::: tile "Iconify Plugin" url:"../plugins/iconify.md" icon:"shapes" description:"Install, cache, and style 200,000+ Iconify icons." /:::
    :::
:::
