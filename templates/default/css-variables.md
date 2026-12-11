---
title: "CSS Variables"
description: "Complete reference of CSS custom properties exposed by the Default template."
---

# CSS Variables

Override any Default template token inside your `theme.customCss` file on `:root` and `:root[data-theme="dark"]`.

## Surfaces & Borders

| Variable | Light Default | Dark Default | Role |
| :--- | :--- | :--- | :--- |
| `--bg-color` | `#ffffff` | `#0c0e12` | Primary reading canvas |
| `--surface-subtle` | `#f8f9fb` | `#11141b` | Subtle panels, table headers, copy buttons |
| `--surface-elevated` | `#f1f3f6` | `#181c26` | Hover states and elevated controls |
| `--sidebar-bg` | `#f8f9fb` | `#090b0e` | Left navigation rail background |
| `--header-bg` | `rgba(255,255,255,0.86)` | `rgba(12,14,18,0.84)` | Sticky translucent header fill |
| `--border-color` | `#e5e8ee` | `rgba(255,255,255,0.085)` | Structural hairline borders |
| `--border-color-hover` | `#cdd4e0` | `rgba(255,255,255,0.18)` | Interactive border highlight |

## Typography & Ink

| Variable | Light Default | Dark Default | Role |
| :--- | :--- | :--- | :--- |
| `--text-heading` | `#0f172a` | `#f1f5f9` | Headings and primary labels |
| `--text-color` | `#27303f` | `#cbd3df` | Body copy |
| `--text-muted` | `#5c6678` | `#8590a3` | Breadcrumbs, TOC links, metadata |
| `--accent-color` | `#0969da` | `#58a6ff` | Active links, focus rings, active nav |
| `--accent-hover` | `#0550ae` | `#79c0ff` | Link and accent hover state |
| `--code-bg` | `#f6f8fa` | `#12161e` | Inline code and fenced block background |
| `--font-family-sans` | `"Inter", system-ui, ...` | Same | Primary UI and body font |
| `--font-family-heading` | `var(--font-family-sans)` | Same | Heading font family |
| `--font-family-mono` | `"JetBrains Mono", ...` | Same | Code blocks and keycaps |

## Layout & Semantic Callouts

| Variable | Default | Role |
| :--- | :--- | :--- |
| `--sidebar-width` | `272px` | Desktop left sidebar width |
| `--header-h` | `56px` | Sticky header height |
| `--radius-sm` / `--radius-md` / `--radius-lg` | `6px` / `8px` / `12px` | Component corner radii |
| `--callout-info` | `#0969da` (light) / `#58a6ff` (dark) | Info callout accent |
| `--callout-tip` | `#059669` (light) / `#34d399` (dark) | Tip and success callout accent |
| `--callout-warning` | `#d97706` (light) / `#fbbf24` (dark) | Warning callout accent |
| `--callout-danger` | `#dc2626` (light) / `#f87171` (dark) | Danger callout accent |

## Example Override

```css "assets/css/custom.css"
:root {
  --accent-color: #0d9488;
  --accent-hover: #0f766e;
  --sidebar-width: 280px;
}

:root[data-theme="dark"] {
  --accent-color: #2dd4bf;
  --accent-hover: #5eead4;
}
```

