---
title: "Layout Options"
description: "Configure header, sidebar, menubar, and frontmatter layouts in the Classic template."
---

The Classic template provides a structured, high-density sidebar shell familiar to traditional documentation portals:

- **Fixed left sidebar**: Full-height sidebar with dedicated full-width Project Switcher row, auto-compact Version + Language row, and collapsible category trees.
- **Standalone header & menubar**: Supports independent `position: "top"` or `position: "header"` menubars alongside breadcrumb page headers.
- **Full v0.11 layout parity**: Supports `doc`, `reference` (2-column OpenAPI console), `article` (blog + RSS), `landing`, and `blank` layouts out of the box.

## Configuration example

```json "docmd.config.json"
{
  "template": "classic",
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
