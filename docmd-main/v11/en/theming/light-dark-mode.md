---
title: "Light & Dark Appearance"
description: "Configure default light, dark, or system appearance, toggle controls, and flash-free data-theme CSS hooks across all docmd templates."
type: guide
---

Every `docmd` template ships with paired light and dark colour tokens and a flash-free inline initialisation script. Control the default mode via `theme.appearance` in `docmd.config.json`.

## Default appearance

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default"
  }
}
```

| Value | Behaviour |
| :--- | :--- |
| `"system"` *(default)* | Follows the reader's OS `prefers-color-scheme` preference automatically. |
| `"light"` | Defaults to light mode regardless of OS preference. |
| `"dark"` | Defaults to dark mode regardless of OS preference. |

## Theme toggle control

The header light/dark toggle is enabled by default. To hide it and lock your site to a single appearance, set `layout.optionsMenu.components.themeSwitch` to `false`:

```json "docmd.config.json"
{
  "theme": {
    "appearance": "dark"
  },
  "layout": {
    "optionsMenu": {
      "components": {
        "themeSwitch": false
      }
    }
  }
}
```

Readers can also press <kbd>T</kbd> anywhere on a page to switch light and dark appearance.

## HTML attribute and CSS overrides

Before first paint, `docmd` sets `data-theme="light"` or `data-theme="dark"` on the root `<html>` element (`:root`). Target dark mode cleanly in your custom stylesheet:

```css "assets/css/custom.css"
:root {
  --accent-color: #0369a1;
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --bg-color: #090b10;
}
```

## Persistence

When a reader toggles light or dark mode manually, their choice is saved in `localStorage` and restored synchronously before CSS paints on every subsequent page load to prevent white-flash glitches.

## Related

::: grids
    ::: grid
        ::: tile "Fonts & Branding" url:"./fonts-branding.md" icon:"palette" description:"Configure built-in palettes, custom colour tokens, and typography presets." /:::
    :::
    ::: grid
        ::: tile "Custom CSS & JS" url:"./custom-css-js.md" icon:"file-code" description:"Load custom stylesheets and SPA-aware client scripts." /:::
    :::
:::
