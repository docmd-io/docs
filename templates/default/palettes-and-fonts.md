---
title: "Palettes & Fonts"
description: "Built-in color palettes, custom palette objects, and typography presets for the Default template."
---

# Palettes & Fonts

The Default template exposes its colors and heading typography through CSS custom properties. Selecting any non-default palette or font emits `data-palette` and `data-font` attributes on `<html>` and loads a single lightweight `docmd-palettes.css` stylesheet automatically.

## Built-in Colour Palettes

| Palette | Light Accent | Dark Accent | Active Sidebar Tint | Live Preview |
| :--- | :--- | :--- | :--- | :--- |
| `default` | `#0369a1` | `#38bdf8` | Soft cobalt | *(Active)* |
| `indigo` | `#4f46e5` | `#818cf8` | Soft indigo | [Preview →](../default-indigo/) |
| `emerald` | `#047857` | `#34d399` | Soft emerald | [Preview →](../default-emerald/) |
| `amber` | `#b45309` | `#fbbf24` | Soft amber | [Preview →](../default-amber/) |
| `rose` | `#be123c` | `#fb7185` | Soft rose | [Preview →](../default-rose/) |
| `violet` | `#7c3aed` | `#a78bfa` | Soft violet | [Preview →](../default-violet/) |
| `slate` | `#0f172a` | `#f1f5f9` | Neutral slate | [Preview →](../default-slate/) |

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

Provide an object to `theme.palette` to inject brand colors directly without adding a custom stylesheet:

| Field | Accepted Formats | Description |
| :--- | :--- | :--- |
| `accent` | Hex, `rgb()`, `hsl()`, `oklch()` | Primary accent and link color in light mode |
| `accentDark` | Hex, `rgb()`, `hsl()`, `oklch()` | Primary accent in dark mode (falls back to `accent`) |
| `bg` | Hex, `rgb()`, `hsl()`, `oklch()` | Reading canvas background in light mode |
| `bgDark` | Hex, `rgb()`, `hsl()`, `oklch()` | Reading canvas background in dark mode |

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

Set `theme.font` to adjust heading and body typography cleanly:

| Preset | Heading Font Stack | Body Font Stack |
| :--- | :--- | :--- |
| `default` | `IBM Plex Sans`, system UI sans | `IBM Plex Sans`, system UI sans |
| `editorial` | `Georgia`, `Iowan Old Style`, `Palatino`, serif | `IBM Plex Sans`, system UI sans |
| `mono` | `IBM Plex Mono`, `JetBrains Mono`, monospace | `IBM Plex Sans`, system UI sans |
| `geometric` | `Plus Jakarta Sans`, `Inter`, sans | `Plus Jakarta Sans`, `Inter`, sans |

```json "docmd.config.json"
{
  "theme": {
    "palette": "slate",
    "font": "editorial"
  }
}
```

