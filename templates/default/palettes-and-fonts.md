---
title: "Palettes & Fonts"
description: "Built-in color palettes, custom accent objects, and typography presets for the Default template."
---

# Palettes & Fonts

Customize the Default template colors and typography in `docmd.config.json` without writing custom CSS.

## Built-in Color Palettes

Set `theme.palette` to any of the built-in presets. When set to `"default"`, docmd skips linking `docmd-palettes.css` for zero extra CSS overhead.

| Palette | Light Accent | Dark Accent | Best For |
| :--- | :--- | :--- | :--- |
| `default` | `#0969da` | `#58a6ff` | General technical documentation |
| `indigo` | `#4f46e5` | `#818cf8` | Developer platforms and APIs |
| `emerald` | `#059669` | `#34d399` | Climate, data, and open-source tools |
| `amber` | `#d97706` | `#fbbf24` | Editorial guides and creative tools |
| `rose` | `#e11d48` | `#fb7185` | Consumer products and design systems |
| `violet` | `#7c3aed` | `#a78bfa` | AI tools and SDKs |
| `slate` | `#0f172a` | `#f1f5f9` | Minimal monochrome docs |

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": "indigo",
    "appearance": "system"
  }
}
```

## Custom Palette Object

Pass an object to `theme.palette` to inject your own brand colors in both light and dark modes:

```json "docmd.config.json"
{
  "theme": {
    "palette": {
      "accent": "#0d9488",
      "accentDark": "#2dd4bf",
      "bg": "#ffffff",
      "bgDark": "#0b0f12"
    }
  }
}
```

## Typography Presets

Set `theme.font` to change the heading and body typography character:

| Preset | Effect |
| :--- | :--- |
| `default` | Clean sans-serif stack (`Inter` + system UI) |
| `editorial` | Serif headings (`Georgia`, `Iowan Old Style`, `Palatino`) paired with sans body |
| `mono` | Monospace headings (`JetBrains Mono`, `SF Mono`) for technical manuals |
| `geometric` | Geometric sans body stack (`Inter`, `Plus Jakarta Sans`) |

```json "docmd.config.json"
{
  "theme": {
    "palette": "slate",
    "font": "editorial"
  }
}
```

