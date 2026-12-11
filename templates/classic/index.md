---
title: "Classic Template"
description: "Complete documentation for @docmd/template-classic, the preserved pre-0.10.4 docmd layout with Sky, Ruby, and Retro palettes."
---

# Classic Template

`@docmd/template-classic` preserves the classic pre-0.10.4 docmd documentation layout as a standalone template package and bundles the **Sky**, **Ruby**, and **Retro** palettes inside a single lightweight `classic-palettes.css` file.

## Installation & Setup

```bash
npx @docmd/core add template-classic
```

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

::: callout info "Migrating from @docmd/themes"
`@docmd/themes` was retired in v0.10.4. Any existing site configured with `theme.name: "sky"`, `"ruby"`, or `"retro"` automatically routes to `@docmd/template-classic` with the matching palette.
:::

## Template Descriptor & Capabilities

| Property | Value |
| :--- | :--- |
| npm package | `@docmd/template-classic` |
| Config key | `"template": "classic"` |
| Overridden slots | `layout` (inherits all shared `@docmd/ui` partials) |
| Declared palettes | `default`, `sky`, `ruby`, `retro` |
| Declared fonts | `default`, `editorial`, `mono`, `geometric` |
| Palette stylesheet | Single `classic-palettes.css` loaded automatically via `PluginDescriptor.paletteCss` |
| Extra CSS on default | `0` extra requests when `palette` and `font` are `"default"` |

## Explore Classic Template

::: grids
    ::: grid
        ::: card title:"Sky, Ruby & Retro Palettes" icon:palette
        Compare palettes, configure fonts, and open live previews of Sky, Ruby, and Retro.

        ::: button "Palettes & Previews" /palettes
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Layout Options" icon:layout-template
        Supported sidebar, header, menubar, banner, and footer configuration options.

        ::: button "Layout Options" /layout-options
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"CSS Variables" icon:sliders
        Complete reference of Classic surface, ink, and spacing tokens.

        ::: button "CSS Variables" /css-variables
        ::: /card
    ::: /grid
::: /grids

