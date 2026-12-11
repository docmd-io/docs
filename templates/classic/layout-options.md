---
title: "Layout Options"
description: "Configuration options supported by @docmd/template-classic."
---

# Classic Layout Options

`@docmd/template-classic` inherits all standard `@docmd/ui` partials and supports every core `layout` configuration key.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `layout.header.enabled` | `boolean` | `true` | Sticky `44px` top header with page title and options menu |
| `layout.sidebar.enabled` | `boolean` | `true` | Fixed `260px` left navigation sidebar |
| `layout.sidebar.collapsible` | `boolean` | `true` | Enables desktop sidebar collapse toggle |
| `layout.menubar.enabled` | `boolean` | `false` | Optional top or header menubar |
| `layout.breadcrumbs` | `boolean` | `true` | Breadcrumb trail above main heading |
| `layout.copyWidgets.enabled` | `boolean` | `true` | Copy Markdown and Copy Context actions |
| `layout.focusMode` | `boolean` | `false` | Distraction-free reading mode (`Alt+F`) |
| `layout.print` | `boolean` | `false` | Print button and clean print stylesheet |
| `layout.footer.style` | `"minimal" \| "complete"` | `"minimal"` | Footer style |
| `layout.spa` | `boolean` | `true` | Scoped SPA navigation within matching scope |

