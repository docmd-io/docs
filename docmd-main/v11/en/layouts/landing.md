---
title: "Landing Page Layout"
description: "Build full-width product homepages and showcase hubs while preserving the site header, search, theme toggle, and footer."
type: guide
---

Use `layout: landing` (aliases `page`, `full`) for full-width product homepages, showcases, and blog index pages. Both the left sidebar and right Table of Contents are hidden by default while your site header, menubar, search, theme toggle, and footer stay intact.

## Basic landing page

Combine `layout: landing` with `::: hero`, `::: grids`, and `::: tile` containers:

```markdown
---
title: "Welcome to Acme Docs"
description: "Documentation and SDK guides for Acme."
layout: landing
---

::: hero layout:split glow:true
# Build reliable APIs

Ship type-safe services with zero boilerplate.

::: button "Quick Start" url:"/getting-started/quick-start" icon:"rocket" /:::

== side
![Acme architecture](/assets/images/hero-preview.webp)
:::

::: grids
    ::: grid
        ::: tile "Quick Start" url:"/getting-started/quick-start" icon:"rocket" description:"Compile your first docs site in under a minute." /:::
    :::
    ::: grid
        ::: tile "API Reference" url:"/layouts/reference" icon:"terminal" description:"Explore REST endpoints with interactive consoles." /:::
    :::
    ::: grid
        ::: tile "Blog" url:"/blog/" icon:"newspaper" description:"Engineering deep dives and migration guides." /:::
    :::
:::
```

## Default chrome controls

`layout: landing` keeps the site header, menubar, search modal, theme switch, and full-width footer while hiding breadcrumbs, previous/next page links, copy widgets, footer Git actions, and the floating AI prompt bar. Override any of these individually in frontmatter (`pageNavigation`, `copyWidgets`, `footerActions`, `sidebar`, `toc`).

## When to choose landing vs blank

- Choose **`layout: landing`** when you want full-width Markdown containers that inherit your template's header, navigation, search, and footer.
- Choose **`layout: blank`** when you are building a bespoke HTML/CSS marketing page with custom navigation or `data-i18n` string replacement.

## Related

::: grids
    ::: grid
        ::: tile "Hero Sections" url:"../content/containers/hero.md" icon:"sparkles" description:"Build split and slider hero headers in Markdown." /:::
    :::
    ::: grid
        ::: tile "Preview Tiles" url:"../content/containers/tile.md" icon:"layout-grid" description:"Create linked icon and cover-image showcase cards." /:::
    :::
    ::: grid
        ::: tile "Blank (No-Style)" url:"./blank.md" icon:"file-code" description:"Strip all template chrome for bespoke HTML/CSS pages." /:::
    :::
:::
