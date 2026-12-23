---
title: "Colour Blocks"
description: "Display design system palettes, brand tokens, and click-to-copy colour swatches in grid or compact pill layouts."
type: container
---

The `colors` and `color` containers render interactive palette cards and compact pills for design systems and theme documentation. Each block computes WCAG relative luminance for readable contrast, displays RGB readouts for hex values, and copies the raw colour value on click.

## Live preview

::: colors
#0369a1 "Ocean Primary" "Primary links and accents"
#0d9488 "Teal Accent" "Highlights and positive states"
#6366f1 "Indigo Accent" "Interactive controls"
#0f172a "Slate Dark" "Primary heading ink"
#f8fafc "Light Surface" "Soft canvas surface"
:::

## Syntax

### Standard palette grid

```markdown
::: colors
#0369a1 "Ocean Primary" "Primary links and focus rings"
#0d9488 "Teal Accent" "Success indicators"
#6366f1 "Indigo Accent" "Interactive controls"
#f8fafc "Light Surface" "Default page canvas"
:::
```

### Compact pill strip

Add `compact` for horizontal inline token pills:

```markdown
::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
:::
```

### Single-line colour block

```markdown
::: color #0369a1 "Ocean Primary" "Brand accent" /:::
```

## Options and attributes

| Field | Required | Description |
| :--- | :---: | :--- |
| `::: colors` / `::: color` | Yes | Opens a multi-line or single-line colour block (`swatches` and `swatch` are supported aliases). |
| `compact` | No | Renders horizontal compact pills instead of full cards. |
| Colour value (1st token) | Yes | Validated CSS colour: `#hex` (3, 4, 6, or 8 digits), `rgb()`, `rgba()`, `hsl()`, `hsla()`, `oklch()`, or `oklab()`. |
| `"Label"` | No | Human-readable token name (defaults to the uppercase colour value). |
| `"Note"` | No | Optional usage description shown beneath values in card layout. |

## Examples

### Compact pill layout

::: colors compact
#0ea5e9 "Sky"
#10b981 "Emerald"
#f59e0b "Amber"
#ef4444 "Rose"
#8b5cf6 "Violet"
:::

### Single-line declaration

::: color #0369a1 "Ocean Primary" "Default docmd accent" /:::

### Modern CSS colour spaces

::: colors
rgb(14, 165, 233) "RGB Sky" "Classic sRGB channel syntax"
hsl(160, 84%, 39%) "HSL Emerald" "Hue, saturation, lightness"
oklch(0.62 0.21 259) "OKLCH Cobalt" "Perceptually uniform gamut"
:::

## Related

::: grids
    ::: grid
        ::: tile "Fonts & Branding" url:"../../theming/fonts-branding.md" icon:"palette" description:"Configure custom palette colours and typography presets." /:::
    :::
    ::: grid
        ::: tile "Templates Overview" url:"../../theming/templates.md" icon:"layout-template" description:"Preview built-in palettes across Default, Classic, and Summer." /:::
    :::
:::
