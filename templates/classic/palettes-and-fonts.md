---
title: "Palettes & Fonts"
description: "Explore built-in colour palettes and typography presets for the Classic template."
---

Set `theme.palette` and `theme.font` in `docmd.config.json` to style the **Classic** template. Palette CSS loads conditionally only when a non-default palette or font is active.

## Built-in palettes

| Palette | Character | Config value |
| :--- | :--- | :--- |
| **Base** | Clean neutral classic documentation styling. | `"palette": "default"` |
| **Sky** | Crisp sky-blue highlights with cool slate surfaces. | `"palette": "sky"` |
| **Ruby** | Rich ruby-red accents with warm neutral contrast. | `"palette": "ruby"` |
| **Retro** | High-contrast vintage terminal-inspired accents and borders. | `"palette": "retro"` |

::: grids
    ::: grid
        ::: tile "Base" url:"/templates/classic/" icon:"palette" badge:"Default" cta:"Current" description:"Clean neutral classic documentation styling." /:::
    :::
    ::: grid
        ::: tile "Sky" url:"/templates/classic-sky/" icon:"palette" cta:"Preview Sky" description:"Crisp sky-blue highlights with cool slate surfaces." /:::
    :::
    ::: grid
        ::: tile "Ruby" url:"/templates/classic-ruby/" icon:"palette" cta:"Preview Ruby" description:"Rich ruby-red accents with warm neutral contrast." /:::
    :::
    ::: grid
        ::: tile "Retro" url:"/templates/classic-retro/" icon:"palette" cta:"Preview Retro" description:"High-contrast vintage terminal-inspired accents and borders." /:::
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
  "template": "classic",
  "theme": {
    "palette": "sky",
    "font": "editorial",
    "appearance": "system"
  }
}
```
