---
title: "Containers"
description: "Complete directory of built-in and plugin Markdown containers in docmd, including syntax rules, canonical /::: self-closing, and nesting."
type: reference
---

`docmd` extends standard Markdown with structured containers for callouts, grids, synced code groups, diffs, filetrees, API parameters, colour palettes, interactive playgrounds, and inline icons. Every container compiles to semantic HTML with zero boilerplate.

![Modular Markdown container blocks illustration](/assets/images/docs/containers-blocks.webp){.size-large .align-centre}

::: callout tip "VitePress and Docusaurus aliases supported" icon:sparkles
Common admonition aliases (`::: info`, `::: note`, `::: tip`, `::: warning`, `::: caution`, `::: danger`, `::: details`) and spaceless syntax (`:::tabs`) work out of the box without rewriting existing Markdown.
:::

## Unified block and inline syntax

Block containers open with `::: <name>` and close with `:::` or explicit `::: /<name>`. Single-line self-closing containers (`button`, `tag`, `icon`, `embed`, `blogs`, and single-line `color`, `tile`, `diff`, `playground`, `openapi`) end with canonical `/:::`:

```markdown
::: card "Architecture Overview" icon:"cpu" # Block container
Supports **Markdown**, code blocks, and nested containers.
::: /card

::: button "Quick Start" url:"/getting-started/quick-start" icon:"rocket" /:::
::: icon check color:success /:::
```

## Available containers

| Container | Keyword | Self-closing | Purpose |
| :--- | :--- | :---: | :--- |
| **[Callouts](callouts.md)** | `callout` | No | Semantic alerts (`info`, `tip`, `warning`, `danger`) |
| **[Cards](cards.md)** | `card` | No | Framed content panels for highlights and grids |
| **[Grids](grids.md)** | `grids`, `grid` | No | Auto-adjusting multi-column layouts |
| **[Preview Tiles](tile.md)** | `tile` | Optional | Linked showcase cards with icons or cover banners |
| **[Blogs & Articles](blogs.md)** | `blogs`, `articles` | Yes | Filterable, paginated article grids and lists |
| **[Tabs](tabs.md)** | `tabs`, `tab` | No | Switchable content panes with cross-page sync |
| **[Code Groups](code-group.md)** | `code-group` | No | Synced multi-language and package-manager code tabs |
| **[Diff Viewer](diff.md)** | `diff` | File mode | Unified and split diffs from inline code or project files |
| **[Filetree](filetree.md)** | `filetree` | No | Visual directory trees with highlights and comments |
| **[Parameters & Fields](param.md)** | `param`, `field` | No | API, CLI, and config parameter definitions with type pills |
| **[Colour Blocks](colors.md)** | `colors`, `color` | Single-line | WCAG auto-contrasted palette cards and click-to-copy pills |
| **[Steps](steps.md)** | `steps`, `step` | No | Numbered workflow timelines with anchor permalinks |
| **[Collapsible & Accordions](collapsible.md)** | `collapsible`, `accordion-group` | No | Disclosure panels and exclusive accordion stacks |
| **[Playground](playground.md)** | `playground` | File mode | Interactive JS, HTML, and CSS runner sandbox |
| **[Mermaid Diagrams](mermaid.md)** | `mermaid` | No | Flowcharts and sequence diagrams with zoom controls |
| **[Hero Sections](hero.md)** | `hero`, `slide` | No | Landing page split headers and scroll-snap sliders |
| **[Changelogs](changelogs.md)** | `changelog`, `log` | No | Timeline-based release histories |
| **[Buttons](buttons.md)** | `button` | Yes | Prominent internal or external navigation links |
| **[Tags](tags.md)** | `tag` | Yes | Coloured version, status, or linked badges |
| **[Icons](icons.md)** | `icon` | Yes | Inline and standalone Lucide or Iconify SVG icons |
| **[Tooltips](tooltip.md)** | `tip`, `tooltip` | Inline | Hoverable term definitions and block wrappers |
| **[URL Embeds](embed.md)** | `embed` | Yes | Zero-latency video and media embeds via `embed-lite` |
| **[OpenAPI](../../plugins/openapi.md)** | `openapi` | File mode | Interactive OpenAPI 3.x reference and Try It console |
| **[Threads](../../plugins/threads.md)** | `threads` | No | Live-server inline review discussions (`docmd serve`) |

## Attribute parsing rules

Container headers accept positional quoted strings, named `key:value` or `key="value"` attributes, and trailing `# comments`:

- **Positional shorthand**: quoted strings map automatically to the primary field (such as `title` or `url`).
- **Named overrides**: `title:"..."`, `url:"..."`, `icon:"..."`, `color:#...` can appear in any order.
- **Inline comments**: text after `#` on the opening or closing marker line is stripped before rendering.

## Nesting and explicit closers

When nesting containers inside one another, use explicit named closers (`::: /callout`, `::: /card`) so every block boundary stays unambiguous:

```markdown
::: card "Async Build Pipeline" icon:"cpu"
    ::: callout info "Incremental cache"
    Unchanged pages skip recompilation via `.docmd/`.
    ::: /callout
    ::: button "Explore Engines" url:"../../engines/index.md" icon:"arrow-right" /:::
::: /card
```

## Related

::: grids
    ::: grid
        ::: tile "Nested Containers" url:"./nested-containers.md" icon:"layers" description:"Composition patterns and nesting guidelines." /:::
    :::
    ::: grid
        ::: tile "MDX Components" url:"../mdx.md" icon:"component" description:"Use JSX syntax for the same underlying container primitives." /:::
    :::
:::
