---
title: "Palettes & Fonts"
description: "Built-in palettes, custom accent colors, and font presets declared by @docmd/template-summer."
---

# Summer Palettes & Fonts

`@docmd/template-summer` ships its own lightweight `summer-palettes.css` declared via `PluginDescriptor.paletteCss`. When you pick any non-default palette or font preset, docmd loads it automatically right after `summer.css`.

## Built-in Palettes

| Palette | Light Accent | Dark Accent | Ring / Tint | Live Preview |
| :--- | :--- | :--- | :--- | :--- |
| `default` | `#fe551b` | `#ff7340` | Warm citrus halo | *(Active)* |
| `ocean` | `#0284c7` | `#38bdf8` | Sky blue halo | [Preview →](../summer-ocean/) |
| `emerald` | `#059669` | `#34d399` | Crisp emerald halo | [Preview →](../summer-emerald/) |
| `indigo` | `#4f46e5` | `#818cf8` | Deep indigo halo | [Preview →](../summer-indigo/) |
| `rose` | `#e11d48` | `#fb7185` | Vivid rose halo | [Preview →](../summer-rose/) |
| `violet` | `#7c3aed` | `#a78bfa` | Soft violet halo | [Preview →](../summer-violet/) |
| `amber` | `#d97706` | `#fbbf24` | Golden amber halo | [Preview →](../summer-amber/) |
| `slate` | `#0f172a` | `#f1f5f9` | Monochrome neutral | [Preview →](../summer-slate/) |

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "palette": "ocean",
    "font": "geometric",
    "appearance": "system"
  }
}
```

## Custom Accent Object

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "palette": {
      "accent": "#2563eb",
      "accentDark": "#60a5fa"
    }
  }
}
```

## Typography Presets

| Preset | Heading / Body Effect |
| :--- | :--- |
| `default` | `Inter` + system UI sans |
| `editorial` | Serif headings (`Georgia`, `Iowan Old Style`, `Palatino`) |
| `mono` | Monospace headings (`--summer-font-mono`) |
| `geometric` | `Inter` + `Plus Jakarta Sans` body stack |

