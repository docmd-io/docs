---
title: "Palettes & Fonts"
description: "Explore built-in colour palettes and typography presets for the Summer template."
---

Set `theme.palette` and `theme.font` in `docmd.config.json` to style the **Summer** template. Palette CSS loads conditionally only when a non-default palette or font is active.

## Built-in palettes

| Palette | Character | Config value |
| :--- | :--- | :--- |
| **Sunset (Base)** | Signature warm solar-orange accent on bright sunlit surfaces. | `"palette": "default"` |
| **Terracotta** | Earthy Mediterranean terracotta clay and warm sand surfaces. | `"palette": "terracotta"` |
| **Lagoon** | Coastal turquoise lagoon accents on crisp airy white. | `"palette": "lagoon"` |
| **Marigold** | Golden marigold warmth with deep espresso ink contrast. | `"palette": "marigold"` |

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

## Typography presets

| Preset | Description |
| :--- | :--- |
| `default` | Balanced technical sans-serif headings and body prose |
| `editorial` | Editorial serif headings paired with clean sans body text |
| `geometric` | Geometric sans-serif styling across headings and UI chrome |
| `mono` | Monospace-forward technical documentation typography |

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "palette": "terracotta",
    "font": "editorial",
    "appearance": "system"
  }
}
```
