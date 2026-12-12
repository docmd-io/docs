---
title: "Color Blocks"
description: "Display design system palettes, brand tokens, and click-to-copy color chips in grid or compact pill layouts in docmd."
---

The `color` / `colors` container renders interactive color cards and compact pills for design systems, brand guidelines, and theme token tables. Each color block automatically computes WCAG relative luminance for readable hover labels, calculates RGB readouts for hex values, and copies the raw color string to the clipboard on click.

## Container Syntax

### Standard Palette Grid

```markdown
::: colors
#0369a1 "Ocean Primary" "Primary links and focus rings"
#0d9488 "Teal Accent" "Success indicators"
#6366f1 "Indigo Accent" "Interactive controls"
#f8fafc "Light Surface" "Default page canvas"
:::
```

### Compact Pill Strip

Add `compact` to render sleek horizontal color pills ideal for inline token references:

```markdown
::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
:::
```

### Single-Line Color Block

```markdown
::: color #0369a1 "Ocean Primary" "Brand accent" /:::
```

## Options & Entry Syntax

| Option / Field | Required | Description |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | Yes | Opens a multi-line or single-line color container (`swatch` / `swatches` work as aliases). |
| `compact` | No | Renders horizontal compact color pills instead of tall palette cards. |
| Color value (1st token) | Yes | Validated CSS color: `#hex` (3, 4, 6, or 8 digits), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `oklch()`, or `oklab()`. |
| `"Label"` (quoted) | No | Human-readable token name (defaults to the uppercase color code). |
| `"Note"` (2nd quoted) | No | Optional usage description displayed beneath the color values in card mode. |

## Live Examples

### Palette Cards (Click Any Card to Copy)

::: colors
#0369a1 "Ocean Primary" "Primary links and accents"
#0d9488 "Teal Accent" "Highlights and positive states"
#6366f1 "Indigo Accent" "Interactive controls"
#0f172a "Slate Dark" "Primary heading ink"
#f8fafc "Light Surface" "Soft canvas surface"
:::

### Compact Pill Layout

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### Single-Line Declaration

::: color #0369a1 "Ocean Primary" "Default docmd accent" /:::

### Modern CSS Color Spaces (`rgb`, `hsl`, `oklch`)

::: colors
rgb(14, 165, 233) "RGB Sky" "Classic sRGB channel syntax"
hsl(160, 84%, 39%) "HSL Emerald" "Hue, saturation, lightness"
oklch(0.62 0.21 259) "OKLCH Cobalt" "Perceptually uniform gamut"
:::
