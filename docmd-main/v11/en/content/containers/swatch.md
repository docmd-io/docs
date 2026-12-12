---
title: "Color Swatches"
description: "Display design system color palettes with WCAG auto-contrast labels, RGB readouts, and click-to-copy hex chips in docmd."
---

The `swatch` container (aliases `swatches` and `colors`) renders interactive color palette cards for design systems, brand guidelines, and theme token documentation. Each card computes WCAG relative luminance automatically for readable hover states and copies the color value to the clipboard on click.

## Container Syntax

```markdown
::: swatch
#0369a1 "Ocean Primary" "Links and active controls"
#0ea5e9 "Sky Highlight" "Hover states and focus rings"
#0f172a "Slate Ink" "Primary heading text"
#f8fafc "Surface Subtle" "Elevated card background"
:::
```

Single-line self-closing syntax is also supported:

```markdown
::: swatch #0369a1 "Ocean Primary" /:::
```

## Line Format

Each line inside `::: swatch` accepts:

1. **Color value**: Hex (`#RGB`, `#RRGGBB`, `#RRGGBBAA`) or CSS color functions (`rgb(...)`, `hsl(...)`, `oklch(...)`). Unsafe CSS strings are rejected automatically.
2. **Label** (optional, quoted): Display name shown below the color chip.
3. **Note** (optional, quoted): Short usage note shown beneath the hex and RGB values.

## Live Example

::: swatch
#0369a1 "Ocean Primary" "Primary interactive accent"
#0ea5e9 "Sky Highlight" "Focus rings and badges"
#0f172a "Slate Ink" "Primary heading text"
#f8fafc "Surface Subtle" "Subtle elevated surface"
:::
