---
title: "Layout Options"
description: "Configure header, sidebar, menubar, and frontmatter layouts in the Summer template."
---

The Summer template is a standalone, airy five-band documentation layout built around a bright top navigation bar:

- **Centred search topbar**: Brand logo left, prominent centred search bar, and Theme Switch + action buttons right.
- **Full-height pinned sidebar**: Spans the entire layout grid height beside both the main content column and footer so navigation stays anchored at the bottom of long pages.
- **Curated warm atmospheres**: Ships four distinct summer atmospheres (`default`, `terracotta`, `lagoon`, `marigold`) paired with all four `theme.font` presets.
- **Full v0.11 layout parity**: Supports `doc`, `reference`, `article`, `landing`, and `blank` layouts.

## Configuration example

```json "docmd.config.json"
{
  "template": "summer",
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
