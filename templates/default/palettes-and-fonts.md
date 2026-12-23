---
title: "Palettes & Fonts"
description: "Explore built-in colour palettes and typography presets for the Default template."
---

Set `theme.palette` and `theme.font` in `docmd.config.json` to style the **Default** template. Palette CSS loads conditionally only when a non-default palette or font is active.

## Built-in palettes

| Palette | Character | Config value |
| :--- | :--- | :--- |
| **Base** | Clean ocean blue accents with subtle cool surfaces. | `"palette": "default"` |
| **Indigo** | Soft indigo sidebar tint and crisp indigo accents for developer platforms. | `"palette": "indigo"` |
| **Emerald** | Fresh emerald accents for open-source tools and infrastructure. | `"palette": "emerald"` |
| **Amber** | Warm amber accents for editorial guides and handbooks. | `"palette": "amber"` |
| **Rose** | Expressive crimson accents for consumer apps and design systems. | `"palette": "rose"` |
| **Violet** | Vibrant violet accents for AI products and SDKs. | `"palette": "violet"` |
| **Slate** | Neutral monochrome slate with high contrast for minimal docs. | `"palette": "slate"` |

::: grids
    ::: grid
        ::: tile "Indigo" url:"/templates/default-indigo/" icon:"palette" cta:"Preview Indigo" description:"Soft indigo sidebar tint and crisp indigo accents for developer platforms." /:::
    :::
    ::: grid
        ::: tile "Emerald" url:"/templates/default-emerald/" icon:"palette" cta:"Preview Emerald" description:"Fresh emerald accents for open-source tools and infrastructure." /:::
    :::
    ::: grid
        ::: tile "Amber" url:"/templates/default-amber/" icon:"palette" cta:"Preview Amber" description:"Warm amber accents for editorial guides and handbooks." /:::
    :::
    ::: grid
        ::: tile "Rose" url:"/templates/default-rose/" icon:"palette" cta:"Preview Rose" description:"Expressive crimson accents for consumer apps and design systems." /:::
    :::
    ::: grid
        ::: tile "Violet" url:"/templates/default-violet/" icon:"palette" cta:"Preview Violet" description:"Vibrant violet accents for AI products and SDKs." /:::
    :::
    ::: grid
        ::: tile "Slate" url:"/templates/default-slate/" icon:"palette" cta:"Preview Slate" description:"Neutral monochrome slate with high contrast for minimal docs." /:::
    :::
:::

## Custom palette object

Define custom light and dark colours directly in `docmd.config.json` without writing a stylesheet:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": {
      "accent": "#0f766e",
      "accentDark": "#2dd4bf",
      "bg": "#ffffff",
      "bgDark": "#090b10"
    }
  }
}
```

## Typography presets

| Preset | Description |
| :--- | :--- |
| `default` | Balanced technical sans-serif headings and body prose |
| `editorial` | Editorial serif headings paired with clean sans body text |
| `geometric` | Geometric sans-serif styling across headings and UI chrome |
| `mono` | Monospace-forward technical documentation typography |

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "editorial",
    "appearance": "system"
  }
}
```
