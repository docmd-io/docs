---
title: "Menubar"
description: "Configure top navigation links, nested dropdowns, right-side icon-only links, and unified sticky header integration."
type: reference
---

`layout.menubar` adds top-level cross-site navigation for sections such as `Docs`, `API`, `Blog`, `Cloud`, and social icon links. In the Default template, enabling the menubar merges it cleanly into the single sticky top header.

## Configuration schema

```json "docmd.config.json"
{
  "layout": {
    "menubar": {
      "enabled": true,
      "position": "top",
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "API", "url": "/api/" },
        { "text": "Blog", "url": "/blog/" },
        {
          "type": "dropdown",
          "text": "Ecosystem",
          "items": [
            { "text": "Cloud Relay", "url": "https://cloud.docmd.io", "description": "Zero-backend BYOK AI portal", "external": true },
            { "text": "Live Editor", "url": "https://live.docmd.io", "description": "Browser Markdown studio", "external": true }
          ]
        }
      ],
      "right": [
        { "icon": "message-circle", "url": "https://github.com/orgs/docmd-io/discussions", "external": true, "ariaLabel": "Discussions" },
        { "icon": "github", "url": "https://github.com/docmd-io/docmd", "external": true, "ariaLabel": "GitHub" }
      ]
    }
  }
}
```

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | Enables the menubar. |
| `position` | `"top" \| "header"` | `"top"` | Fixed at viewport top or inline above the page header (Classic and Summer). |
| `left` | `MenubarItem[]` | `[]` | Items aligned to the left region. |
| `right` | `MenubarItem[]` | `[]` | Items aligned to the right region (rendered before Search and Theme controls). |

## Supported item types

Each item in `left` or `right` accepts `text` (alias `title`), `url` (alias `path`), `icon`, `ariaLabel`, `description`, `external`, and `items`:

- **Standard link**: supply `text` and `url` (plus optional `icon` and `external: true`).
- **Icon-only utility link**: omit `text`, supply `icon` and `ariaLabel` (ideal for GitHub, Discussions, Discord, or Live Editor icons in `right`).
- **Brand title**: set `"type": "title"` to render a weighted brand header link.
- **Nested dropdown**: set `"type": "dropdown"` with an `items` array; each child item supports an optional `description` line shown below its label.

## Unified top header in Default template

In the Default template, enabling `layout.menubar` merges your links into the single sticky top header rather than stacking two bars:

- **Left items** sit immediately after your brand logo and horizontal scroll smoothly with faded edges if links exceed viewport width.
- **Right items** render cleanly before Search, Theme Switch, and Sponsor controls, separated by a vertical hairline.
- **Mobile drawer**: below `1024px`, all menubar links and dropdowns fold automatically into the slide-out navigation drawer.

Classic and Summer templates render standalone `position: "top"` and `position: "header"` bars.

## Utility menu placement and styling

To place global Search and Theme controls inside a standalone menubar (Classic/Summer), set `layout.optionsMenu.position` to `"menubar"`. Override menubar tokens in custom CSS:

```css
:root {
  --menubar-h: 46px;
  --menubar-bg: var(--bg-color);
  --menubar-border: var(--border-color);
  --menubar-text: var(--text-color);
}
```

## Related

::: grids
    ::: grid
        ::: tile "Layout & UI Zones" url:"./layout-ui.md" icon:"layout" description:"Configure headers, options menus, TOC dock, and footers." /:::
    :::
    ::: grid
        ::: tile "Site Banner" url:"./site-banner.md" icon:"megaphone" description:"Add dismissible top announcements above the menubar." /:::
    :::
:::
