---
title: "Layout Options"
description: "Configure header, sidebar, menubar, and frontmatter layouts in the Default template."
---

The Default template renders a balanced three-column documentation shell on desktop viewports:

- **Unified sticky top header**: Merges logo, optional `layout.menubar` links (with smooth horizontal scroll overflow), Search, Theme Switch, and right icon-only utilities into a single translucent bar.
- **Melting palette-tinted sidebar**: Full-height navigation rail with grouped Project Switcher, Version dropdown, and auto-compact Language switcher.
- **Right TOC utility dock**: Anchors table of contents links above a fixed utility dock holding inline Git commit history, Edit this page, Scroll to top, and the docked AI Assistant prompt bar.
- **Responsive drawer**: Below `1024px`, the sidebar and menubar links fold cleanly into a slide-out mobile drawer.

## Configuration example

```json "docmd.config.json"
{
  "template": "default",
  "layout": {
    "spa": true,
    "breadcrumbs": true,
    "header": { "enabled": true },
    "sidebar": { "collapsible": true, "defaultCollapsed": false },
    "optionsMenu": {
      "position": "header",
      "components": { "search": true, "themeSwitch": true }
    },
    "footer": { "style": "minimal", "outputLinks": true }
  }
}
```

## Supported frontmatter layouts

Switch any page independently using YAML frontmatter `layout`:

- `doc` *(default)*: standard three-column documentation layout.
- `reference`: wide two-column layout for OpenAPI specs and SDK references.
- `article`: editorial reading column with recent-posts rail and share bar.
- `landing`: full-width canvas with site header and footer intact.
- `blank`: zero-chrome HTML canvas with optional `components:` opt-in.
