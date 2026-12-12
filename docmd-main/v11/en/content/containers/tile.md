---
title: "Preview Tiles"
description: "Build rich linked preview cards with icons, cover images, badges, and balanced grid layouts in docmd."
---

The `tile` container (alias `preview-tile`) creates full-card clickable navigation previews with either a Lucide icon badge or a 16:9 cover image banner, an optional status badge, Markdown description, and a bottom-aligned action footer. Tiles span full width when used standalone and stretch to equal heights automatically inside `::: grids`.

## Container Syntax

### Icon Tile

```markdown
::: tile "Getting Started" url:"/getting-started/quick-start" icon:"rocket" badge:"Guide" cta:"Read guide"
Install docmd and compile your first site in under 30 seconds.
:::
```

### Cover Image Banner Tile

```markdown
::: tile "Default Template" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"v0.11"
Border-free editorial layout with live palettes and docked AI assistant.
:::
```

## Options & Attributes

| Attribute | Default | Description |
| :--- | :--- | :--- |
| `title` | 1st positional | Tile heading displayed in bold. |
| `url` / `href` / `link` | 2nd positional | Destination URL. Omit for a static non-linked preview card. External `https://` URLs open in a new tab with an external arrow (`↗`). |
| `icon` | None | Lucide icon name rendered inside an accent-tinted badge. |
| `image` / `img` / `cover` | None | Cover image URL rendered in a 16:9 top media banner (`http(s):` or root-relative `/...`). |
| `badge` / `tag` | None | Optional pill badge aligned to the top-right of the tile header. |
| `cta` | `Explore` / `Open` | Custom bottom link label shown alongside the arrow. |

## Live Examples

### Equal-Height Grid of Icon Tiles

::: grids
::: grid
::: tile "Synced Code Groups" url:"/content/containers/code-group" icon:"code-2" badge:"New"
Language-agnostic tabbed code blocks that remember reader preferences across pages.
:::
:::
::: grid
::: tile "OpenAPI Reference" url:"/plugins/openapi" icon:"terminal" badge:"Interactive" cta:"Inspect OpenAPI"
Wide two-column endpoint documentation with synced code samples and an interactive Live or Mock API Console.
:::
:::
:::

### Cover Image Banner Tile & External Link Tile

::: grids
::: grid
::: tile "Visual Documentation Preview" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"Template" cta:"Preview default"
Clean editorial spacing, live palette switching, and zero-config navigation.
:::
:::
::: grid
::: tile "docmd on GitHub" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"Open Source" cta:"View repository"
Browse the monorepo source code, release notes, and community plugins on GitHub.
:::
:::
:::

### Standalone Full-Width & Static Tiles

::: tile "Filetree & Diff Viewers" url:"/content/containers/diff" icon:"git-compare" cta:"Compare diffs"
Standalone tiles expand cleanly to fill the main reading column without needing a grid wrapper.
:::

::: tile "Static Preview Tile (No Link)" icon:"layers" badge:"Info"
Omit `url` when you want a crisp highlighted feature card without navigation behavior.
:::
