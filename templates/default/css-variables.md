---
title: "CSS Variables"
description: "Core colour, layout, typography, and image CSS custom properties exposed by the Default template."
---

Override any token below inside a stylesheet registered under `theme.customCss`. Custom CSS loads last in the cascade so your overrides take precedence cleanly without `!important`.

## Core tokens

| Variable | Default (Light) | Purpose |
| :--- | :--- | :--- |
| `--accent-color` | `#0369a1` | Primary interactive links, active nav, and focus accents |
| `--accent-hover` | `#075985` | Hover state for primary buttons and links |
| `--accent-soft` | Tint mix | Soft background tint for badges and focus halos |
| `--bg-color` | `#ffffff` | Main content canvas background |
| `--surface-subtle` | `#f8fafc` | Sidebar, cards, and subtle elevated panels |
| `--text-color` | `#1e293b` | Body prose colour |
| `--text-heading` | `#0f172a` | Heading ink colour |
| `--text-muted` | `#64748b` | Secondary captions, breadcrumbs, and TOC items |
| `--border-color` | Hairline mix | Structural dividers and card strokes |
| `--sidebar-width` | `268px` | Left navigation sidebar width |
| `--header-h` / `--menubar-h` | `58px` / `46px` | Sticky top header height tokens |
| `--image-shadow` | Soft elevation | Default shadow for border-free body images |
| `--image-border-radius` | `12px` | Corner radius for body images |
| `--image-border-color` | Subtle border | Border colour when `.with-border` is applied |
| `--font-family-sans` | IBM Plex Sans | Base UI and body prose font stack |
| `--font-family-mono` | IBM Plex Mono | Inline code and fenced block font stack |

## Override example

```css "assets/css/custom.css"
:root {
  --image-border-radius: 10px;
  --image-shadow: 0 6px 20px -6px rgba(15, 23, 42, 0.12);
}
```
