---
title: "Summer Template"
description: "Bright, airy top-bar documentation layout with centred search, pinned full-height sidebar, and four curated warm atmospheres."
---

Bright, airy top-bar documentation layout with centred search, pinned full-height sidebar, and four curated warm atmospheres.

## Quick setup

```bash
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "palette": "default",
    "font": "default",
    "appearance": "system"
  }
}
```

## Live palettes

Select any palette below to preview a live site rendered with the **Summer** template (switch light and dark mode in the header at any time):

::: grids
    ::: grid
        ::: tile "Sunset (Base)" url:"/templates/summer/" icon:"palette" badge:"Default" cta:"Current" description:"Signature warm solar-orange accent on bright sunlit surfaces." /:::
    :::
    ::: grid
        ::: tile "Terracotta" url:"/templates/summer-terracotta/" icon:"palette" cta:"Preview Terracotta" description:"Earthy Mediterranean terracotta clay and warm sand surfaces." /:::
    :::
    ::: grid
        ::: tile "Lagoon" url:"/templates/summer-lagoon/" icon:"palette" cta:"Preview Lagoon" description:"Coastal turquoise lagoon accents on crisp airy white." /:::
    :::
    ::: grid
        ::: tile "Marigold" url:"/templates/summer-marigold/" icon:"palette" cta:"Preview Marigold" description:"Golden marigold warmth with deep espresso ink contrast." /:::
    :::
:::

## Template summary

| Property | Value |
| :--- | :--- |
| **Package** | `@docmd/template-summer` |
| **Config key** | `"template": "summer"` |
| **Built-in palettes** | `default`, `terracotta`, `lagoon`, `marigold` |
| **Typography presets** | `default`, `editorial`, `geometric`, `mono` |
| **Supported layouts** | `doc`, `reference`, `article`, `landing`, `blank` |

## Explore Summer

::: grids
    ::: grid
        ::: tile "Palettes & Fonts" url:"/palettes-and-fonts" icon:"palette" description:"Compare colour swatches, custom palette tokens, and typography presets." /:::
    :::
    ::: grid
        ::: tile "Layout Options" url:"/layout-options" icon:"layout-template" description:"Configure header, sidebar, menubar, and page layouts." /:::
    :::
    ::: grid
        ::: tile "CSS Variables" url:"/css-variables" icon:"sliders" description:"Override surface, accent, typography, and image CSS custom properties." /:::
    :::
    ::: grid
        ::: tile "Components" url:"/components" icon:"layout-grid" description:"Inspect callouts, code groups, diffs, filetrees, and tables live." /:::
    :::
:::
