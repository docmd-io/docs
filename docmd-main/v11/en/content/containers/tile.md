---
title: "Preview Tiles"
description: "Build rich linked preview cards with icons, cover images, badges, and balanced grid layouts in docmd."
---

The `tile` container (alias `preview-tile`) creates full-card clickable navigation previews with either a Lucide icon badge or a 16:9 cover image banner, an optional status pill, Markdown description, and a bottom-aligned action arrow. Tiles automatically span full width standalone or stretch to equal heights inside `::: grids`.

## Container Syntax

```markdown
::: tile "Getting Started" url:"/getting-started/quick-start" icon:"rocket" badge:"Guide" cta:"Read guide"
Install docmd and compile your first site in under 30 seconds.
:::
```

With a cover image banner:

```markdown
::: tile "Default Template" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"New"
Border-free editorial layout with live palettes and docked AI assistant.
:::
```

## Supported Attributes

| Attribute | Description |
| :--- | :--- |
| `title` | Tile heading (1st positional argument). |
| `url` / `href` / `link` | Destination URL (2nd positional argument). External links open in a new tab automatically. |
| `icon` | Optional Lucide icon rendered in an accent-tinted badge. |
| `image` / `img` / `cover` | Optional cover image rendered in a 16:9 top media banner. |
| `badge` / `tag` | Optional pill badge aligned to the top-right of the tile header. |
| `cta` | Custom bottom link label (defaults to `Explore` for internal links and `Open` for external links). |

## Live Grid Example

::: grids
::: grid
::: tile "Synced Code Groups" url:"/content/containers/code-group" icon:"code-2" badge:"New"
Language-agnostic tabbed code blocks that remember reader preferences across pages.
:::
:::
::: grid
::: tile "OpenAPI Reference" url:"/plugins/openapi" icon:"terminal" badge:"Interactive"
Wide two-column endpoint documentation with synced code samples and Live or Mock Try It requests.
:::
:::
:::
