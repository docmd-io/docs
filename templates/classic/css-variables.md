---
title: "CSS Variables"
description: "Core colour, layout, typography, and image CSS custom properties exposed by the Classic template."
---

Override any token below inside a stylesheet registered under `theme.customCss`. Custom CSS loads last in the cascade so your overrides take precedence cleanly without `!important`.

## Core tokens

| Variable | Purpose |
| :--- | :--- |
| `--accent-color` | Active navigation links, headings, and interactive highlights |
| `--bg-color` | Main document canvas background |
| `--sidebar-bg` | Fixed left sidebar surface colour |
| `--sidebar-width` | Left navigation column width |
| `--text-color` / `--text-muted` | Primary prose and muted metadata text |
| `--border-color` | Sidebar, card, and table borders |
| `--image-shadow` | Optional elevation shadow (`.with-shadow`) |
| `--image-border-radius` | Body image corner radius |
| `--image-border-color` | Image frame border (`.with-border`) |
| `--font-family-sans` / `--font-family-mono` | UI prose and monospace font stacks |

## Override example

```css "assets/css/custom.css"
:root {
  --image-border-radius: 10px;
  --image-shadow: 0 6px 20px -6px rgba(15, 23, 42, 0.12);
}
```
