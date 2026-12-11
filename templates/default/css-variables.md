---
title: "CSS Variables"
description: "Complete reference of CSS custom properties exposed by the Default template."
---

# CSS Variables

Override any Default template token inside a custom stylesheet listed in `theme.customCss`.

## Surfaces & Borders

| Variable | Light Default | Dark Default | Role |
| :--- | :--- | :--- | :--- |
| `--bg-color` | `#ffffff` | `#0b0d12` | Primary reading canvas |
| `--surface-subtle` | `#f6f8fb` | `#11151d` | Soft cards, collapsibles, table headers, copy controls |
| `--surface-elevated` | `#eef1f6` | `#171c27` | Hover backgrounds and elevated surfaces |
| `--sidebar-bg` | `#f6f8fb` | `#080a0e` | Left sidebar ambient base |
| `--header-bg` | `rgba(255,255,255,0.84)` | `rgba(11,13,18,0.82)` | Translucent sticky header surface |
| `--border-color` | `rgba(15,23,42,0.075)` | `rgba(255,255,255,0.07)` | Light hairline dividers where required |
| `--border-color-hover` | `rgba(15,23,42,0.15)` | `rgba(255,255,255,0.14)` | Interactive hairline highlight |

## Typography & Ink

| Variable | Light Default | Dark Default | Role |
| :--- | :--- | :--- | :--- |
| `--text-heading` | `#0f172a` | `#f1f5f9` | Headings and primary UI labels |
| `--text-color` | `#2b3445` | `#c8d0de` | Prose body ink |
| `--text-muted` | `#556073` | `#828ea3` | Breadcrumbs, TOC links, metadata |
| `--accent-color` | `#0369a1` | `#38bdf8` | Active links, focus outlines, melting sidebar tint |
| `--accent-hover` | `#075985` | `#7dd3fc` | Hover state for accents and links |
| `--code-bg` | `#f5f7fb` | `#11151e` | Inline code and fenced block background |
| `--font-family-sans` | `"IBM Plex Sans", system-ui, ...` | Same | Primary UI and body font |
| `--font-family-heading` | `var(--font-family-sans)` | Same | Heading font stack |
| `--font-family-mono` | `"IBM Plex Mono", ...` | Same | Code blocks and keycaps |

## Layout & Semantic Callouts

| Variable | Default | Role |
| :--- | :--- | :--- |
| `--sidebar-width` | `268px` | Desktop left sidebar width |
| `--header-h` | `58px` | Sticky header height |
| `--radius-sm` / `--radius-md` / `--radius-lg` | `6px` / `8px` / `12px` | Component border radii |
| `--callout-info` | `#0369a1` (light) / `#38bdf8` (dark) | Info callout tone |
| `--callout-tip` | `#047857` (light) / `#34d399` (dark) | Tip and success callout tone |
| `--callout-warning` | `#b45309` (light) / `#fbbf24` (dark) | Warning callout tone |
| `--callout-danger` | `#b91c1c` (light) / `#f87171` (dark) | Danger callout tone |

## Example Override

```css "assets/css/custom.css"
:root {
  --accent-color: #0d9488;
  --accent-hover: #0f766e;
  --sidebar-width: 284px;
}

:root[data-theme="dark"] {
  --accent-color: #2dd4bf;
  --accent-hover: #5eead4;
}
```

