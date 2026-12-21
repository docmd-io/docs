---
title: "Palettes & Fonts"
description: "Curated Summer-exclusive atmospheres, custom accent colours, and font presets declared by @docmd/template-summer."
---

# Summer Palettes & Fonts

`@docmd/template-summer` ships its own lightweight `summer-palettes.css` declared via `PluginDescriptor.paletteCss`. Rather than copying the Default template's accent swaps, Summer offers four curated warm atmospheres that tune background warmth, surface tints, subtle borders, and dark-mode undertones together.

## Built-in Palettes

| Palette | Light Accent | Dark Accent | Atmosphere | Live Preview |
| :--- | :--- | :--- | :--- | :--- |
| `default` | `#fe551b` | `#ff8a5c` | Sunlit citrus on crisp white | *(Active)* |
| `terracotta` | `#c2410c` | `#fb923c` | Mediterranean clay & warm linen | [Preview →](../summer-terracotta/) |
| `lagoon` | `#0f766e` | `#2dd4bf` | Coastal turquoise & sea-glass mist | [Preview →](../summer-lagoon/) |
| `marigold` | `#b45309` | `#fbbf24` | Golden hour honey & sunlit cream | [Preview →](../summer-marigold/) |

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "palette": "terracotta",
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
      "accent": "#c2410c",
      "accentDark": "#fb923c"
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
