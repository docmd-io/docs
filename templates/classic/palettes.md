---
title: "Palettes & Fonts"
description: "Configure and preview the Sky, Ruby, and Retro palettes declared by @docmd/template-classic."
---

# Classic Palettes & Fonts

`@docmd/template-classic` declares its palettes in its `PluginDescriptor`. When you pick a non-default palette or font preset, docmd sets `data-palette` / `data-font` on `<html>` and loads `classic-palettes.css` automatically right after `docmd-classic.css`.

## Live Previews

::: grids
    ::: grid
        ::: card title:"Classic: Sky" icon:cloud
        Cool blue accents, soft slate sidebar, and crisp sky-tinted code surfaces.

        ::: button "Preview Sky" ../classic-sky/
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Classic: Ruby" icon:gem
        Warm serif headings, deep crimson accents, and a ruby underline rule on H1.

        ::: button "Preview Ruby" ../classic-ruby/
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Classic: Retro" icon:terminal
        Solarized amber light mode, phosphor green dark mode, and monospace callout prefixes.

        ::: button "Preview Retro" ../classic-retro/
        ::: /card
    ::: /grid
::: /grids

## Palette Reference

| Palette | Light Canvas / Accent | Dark Canvas / Accent | Signature Details |
| :--- | :--- | :--- | :--- |
| `default` | `#ffffff` / `#068ad5` | `#0d0d0f` / `#38bdf8` | Neutral grey chrome, zero extra palette CSS |
| `sky` | `#ffffff` / `#0097ff` | `#0f172a` / `#3b82f6` | Cool blue-slate sidebar and blue-tinted inline code |
| `ruby` | `#ffffff` / `#b30000` | `#1a0a0a` / `#ff5252` | Serif headings and crimson-to-plum H1 rule |
| `retro` | `#fdf6e3` / `#916400` | `#111311` / `#33ff33` | Monospace headings, sharp `3px` radii, `:: INFO ::` callout prefixes |

```json "docmd.config.json"
{
  "template": "classic",
  "theme": {
    "palette": "retro",
    "appearance": "dark"
  }
}
```

## Typography Presets

Classic also supports `theme.font` (`default`, `editorial`, `mono`, `geometric`) inside `classic-palettes.css`:

| Preset | Effect |
| :--- | :--- |
| `default` | `Inter` headings and body |
| `editorial` | Serif headings (`Georgia`, `Iowan Old Style`, `Palatino`) |
| `mono` | Monospace headings (`JetBrains Mono`, `SF Mono`) |
| `geometric` | Geometric sans stack (`Inter`, `Plus Jakarta Sans`) |

