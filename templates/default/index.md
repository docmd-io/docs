---
title: "Default Template"
description: "Complete documentation for the built-in docmd Default template shipped with @docmd/ui."
---

# Default Template

The **Default** template ships built into `@docmd/ui`. Every new docmd project renders with it automatically with zero extra packages to install.

## Quick Setup

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default",
    "codeHighlight": true
  }
}
```

## Template Capabilities

| Capability | Value |
| :--- | :--- |
| Package | Built into `@docmd/ui` (no extra install) |
| Config key | `"template": "default"` (or omit `template`) |
| Built-in palettes | `default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate` |
| Custom palette object | Supported (`accent`, `accentDark`, `bg`, `bgDark`) |
| Typography presets | `default`, `editorial`, `mono`, `geometric` |
| Extra CSS on default | `0` extra requests (`docmd-palettes.css` loads only when non-default palette/font is active) |
| RTL & i18n | Full logical-property RTL support (`dir="rtl"`) |
| SPA & Transitions | Scoped SPA swaps + native `@view-transition` cross-document fades |

## Configuration Reference

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `template` | `string` | `"default"` | Selects the active template |
| `theme.appearance` | `"system" \| "light" \| "dark"` | `"system"` | Default light/dark mode before user toggle |
| `theme.palette` | `string \| object` | `"default"` | Named palette or custom hex/OKLCH object |
| `theme.font` | `string` | `"default"` | Heading/body font preset |
| `theme.codeHighlight` | `boolean` | `true` | Enables syntax highlighting stylesheets |
| `theme.toc` | `boolean` | `true` | Shows or hides the right-rail Table of Contents |
| `theme.customCss` | `string[]` | `[]` | User CSS files loaded after template and palette styles |

## Explore Default Template

::: grids
    ::: grid
        ::: card title:"Palettes & Fonts" icon:palette
        Built-in color palettes, custom accent objects, and typography presets.

        ::: button "Palettes & Fonts" /palettes-and-fonts
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Layout Options" icon:layout-template
        Configure header, sidebar, menubar, banners, footer, focus mode, and switchers.

        ::: button "Layout Options" /layout-options
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"CSS Variables" icon:sliders
        Full reference of surface, ink, border, callout, and layout CSS custom properties.

        ::: button "CSS Variables" /css-variables
        ::: /card
    ::: /grid
::: /grids

