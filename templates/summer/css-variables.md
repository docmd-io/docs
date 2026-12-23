---
title: "CSS Variables"
description: "Core colour, layout, typography, and image CSS custom properties exposed by the Summer template."
---

Override any token below inside a stylesheet registered under `theme.customCss`. Custom CSS loads last in the cascade so your overrides take precedence cleanly without `!important`.

## Core tokens

| Variable | Default (Light) | Purpose |
| :--- | :--- | :--- |
| `--summer-accent` | `#fe551b` | Primary accent colour for links, active nav, and buttons |
| `--summer-accent-soft` | `#fff3ed` | Soft tinted surface for badges and active sidebar items |
| `--summer-bg` | `#ffffff` | Page canvas background |
| `--summer-bg-subtle` | `#fafafa` | Subtle alternate surface for footers and code blocks |
| `--summer-fg` / `--summer-fg-soft` | `#1d1d1d` / `#4a4a4a` | Heading and body prose colours |
| `--summer-border` | `#e5e5e5` | Structural borders and dividers |
| `--summer-sidebar-width` | `288px` | Left navigation column width |
| `--summer-toc-width` | `240px` | Right Table of Contents column width |
| `--image-shadow` | Soft elevation | Body image elevation token |
| `--image-border-radius` | `12px` | Body image corner radius |
| `--summer-font-sans` / `--summer-font-mono` | Inter / JetBrains Mono | Typography font stacks |

## Override example

```css "assets/css/custom.css"
:root {
  --image-border-radius: 10px;
  --image-shadow: 0 6px 20px -6px rgba(15, 23, 42, 0.12);
}
```
