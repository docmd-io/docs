---
title: "Default Template"
description: "Built-in modern docmd template shipped with @docmd/ui, featuring zero extra dependencies, CSS custom property palettes, and typography presets."
---

# Default Template

The **Default** template ships built into `@docmd/ui`. Every new docmd project uses it automatically with zero additional packages or configuration.

## Quick Setup

No installation is needed. You can omit `template` completely or declare it explicitly:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

## Key Capabilities

- **Zero extra runtime requests** on default palette and font.
- **Built-in color palettes**: `default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`, plus custom hex/OKLCH accent objects.
- **Typography presets**: `default`, `editorial`, `mono`, and `geometric`.
- **Full feature coverage**: grouped workspace switcher, version dropdown, i18n RTL support, sticky right-rail TOC, focus mode, print stylesheet, and cross-document view transitions.

## Explore Template Docs

::: cards
::: card "Palettes & Fonts" /palettes-and-fonts
Configure built-in color palettes, custom accent objects, and heading typography presets.
:::
::: card "CSS Variables" /css-variables
Override surface, ink, border, header, and callout tokens in your custom CSS.
:::
::: card "Components" /components
Preview callouts, tabs, code blocks, steps, cards, and tables live.
:::
:::

