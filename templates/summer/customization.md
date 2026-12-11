---
title: "Customization"
description: "Configure palettes, typography presets, and appearance modes in @docmd/template-summer."
---

# Customization

Summer supports docmd universal palettes, custom accent objects, typography presets, and light/dark appearance modes.

## Accent Palettes

By default, Summer uses its signature warm orange accent (`#fe551b`). You can swap it using any built-in default palette (`indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`) or a custom palette object:

```json "docmd.config.json"
{
  "template": "summer",
  "theme": {
    "palette": "emerald",
    "font": "geometric",
    "appearance": "system"
  }
}
```

## Custom Accent Color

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

