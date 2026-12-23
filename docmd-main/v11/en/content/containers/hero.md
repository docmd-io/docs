---
title: "Hero Sections"
description: "Build landing page headers with split media panels, ambient glow effects, and scroll-snap sliders directly in Markdown."
type: container
---

The `hero` container renders full-bleed landing page headers with split text-and-media layouts, radial background glow, and multi-slide carousels without writing raw HTML layouts.

## Live preview

::: hero layout:split glow:true
<p style="font-size:2rem;font-weight:750;line-height:1.15;margin:0 0 0.5rem;">docmd</p>

Isomorphic Markdown compiler. Documentation for humans and AI agents.

::: button "Quick Start" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero

## Syntax

```markdown
::: hero layout:slider glow:true
::: slide
# Fast Static Builds
Compile Markdown into static HTML, offline search, and AI outputs in one command.
::: /slide

::: slide
# AI-Ready Knowledge
Generate llms.txt, OKF concept graphs, and a local MCP server automatically.
::: /slide
::: /hero
```

## Options and attributes

| Attribute | Values | Default | Description |
| :--- | :--- | :--- | :--- |
| `layout` | `split` \| `slider` | Default centred | `split` divides text and media via `== side`; `slider` creates a scroll-snap carousel. |
| `glow` | `true` \| `false` | `false` | Adds a subtle radial accent glow behind the hero container. |
| `::: slide` | Sub-container | - | Wraps each carousel slide inside `layout:slider` (legacy `== slide` also supported). |
| `== side` | Separator | - | Splits primary text (left) from media (right) inside `layout:split`. |

## Examples

### Split header layout

```markdown
::: hero layout:split glow:true
# docmd
Documentation for humans and AI agents.

::: button "Quick Start" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero
```

### Multi-slide carousel

::: hero layout:slider
::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">Isomorphic Core Engine</p>

Compiles statically at build time and runs client-side for instant live previews.
::: /slide

::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">AI Context Generation</p>

Emits structured `llms.txt` and Open Knowledge Format bundles alongside every build.
::: /slide
::: /hero

::: callout tip "Mobile stacking order" icon:lightbulb
Place primary calls to action (`::: button`) before `== side` so text and buttons appear above images or videos on narrow viewports.
:::

## Related

::: grids
    ::: grid
        ::: tile "Landing Page Layout" url:"../../layouts/landing.md" icon:"layout-dashboard" description:"Pair hero sections with full-width landing pages." /:::
    :::
    ::: grid
        ::: tile "Preview Tiles" url:"./tile.md" icon:"layout-grid" description:"Follow a hero header with clickable feature tiles." /:::
    :::
:::
