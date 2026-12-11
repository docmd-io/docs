---
title: "Summer Template"
description: "Complete documentation for @docmd/template-summer, a bright top-bar documentation layout with warm halo accents."
---

# Summer Template

`@docmd/template-summer` provides a bright, spacious three-column layout with a full-width top bar, centered search pill, sub-navigation menubar below the logo bar, and warm citrus accents (`#fe551b`).

## Installation & Setup

```bash
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

## Template Descriptor & Capabilities

| Property | Value |
| :--- | :--- |
| npm package | `@docmd/template-summer` |
| Config key | `"template": "summer"` |
| Overridden slots | `layout`, `404`, `menubar`, `footer`, `toc`, `options-menu` |
| Declared palettes | `default`, `ocean`, `emerald`, `indigo`, `rose`, `violet`, `amber`, `slate` |
| Declared fonts | `default`, `editorial`, `mono`, `geometric` |
| Palette stylesheet | Single `summer-palettes.css` loaded automatically via `PluginDescriptor.paletteCss` |
| Extra CSS on default | `0` extra requests when `palette` and `font` are `"default"` |

## Explore Summer Template

::: grids
    ::: grid
        ::: card title:"Palettes & Fonts" icon:palette
        Swap Summer accent palettes, custom accent colors, and typography presets.

        ::: button "Palettes & Fonts" /palettes-and-fonts
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Layout Options" icon:layout-template
        Understand Summer top bar, sub-navigation, search placement, and footer layout.

        ::: button "Layout Options" /layout-options
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"CSS Variables" icon:sliders
        Complete reference of --summer-* design tokens.

        ::: button "CSS Variables" /css-variables
        ::: /card
    ::: /grid
::: /grids

