---
title: "Classic Template"
description: "Structured fixed-sidebar documentation layout preserving the classic docmd aesthetic with Sky, Ruby, and Retro colour palettes."
---

Structured fixed-sidebar documentation layout preserving the classic docmd aesthetic with Sky, Ruby, and Retro colour palettes.

## Quick setup

```bash
npx @docmd/core add template-classic
```

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "palette": "default",
    "font": "default",
    "appearance": "system"
  }
}
```

## Live palettes

Select any palette below to preview a live site rendered with the **Classic** template (switch light and dark mode in the header at any time):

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

## Template summary

| Property | Value |
| :--- | :--- |
| **Package** | `@docmd/template-classic` |
| **Config key** | `"template": "classic"` |
| **Built-in palettes** | `default`, `sky`, `ruby`, `retro` |
| **Typography presets** | `default`, `editorial`, `geometric`, `mono` |
| **Supported layouts** | `doc`, `reference`, `article`, `landing`, `blank` |

## Explore Classic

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
