---
title: "Layout & UI Zones"
description: "Configure headers, title formatting, page action pills, the TOC utility dock, keyboard shortcuts, Focus Mode, options menu, and footers."
type: reference
---

Every `docmd` page is composed of six layout zones configured under `layout` in `docmd.config.json`: Menubar, Header, Sidebar, Content Area, Table of Contents (TOC), and Footer.

## Header and title formatting

Control top header visibility, breadcrumbs, and browser `<title>` delimiters:

```json "docmd.config.json"
{
  "layout": {
    "header": { "enabled": true },
    "breadcrumbs": true,
    "titleSeparator": "-",
    "titleAppend": true
  }
}
```

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `layout.header.enabled` | `boolean` | `true` | Shows or hides the persistent top header bar. |
| `layout.breadcrumbs` | `boolean` | `true` | Displays hierarchical breadcrumbs above page titles. |
| `layout.titleSeparator` | `string` | `"-"` | Delimiter placed with spaces between page title and site title. |
| `layout.titleAppend` | `boolean` | `true` | Appends the global site title to `<title>` and social cards. |
| `layout.spa` | `boolean` | `true` | Enables client-side SPA routing without full reloads. |
| `layout.transitions` | `boolean` | `true` | Enables smooth content opacity transitions between pages. |

Use frontmatter `hideTitle: true` or `titleAppend: false` to override individual pages.

## Page actions and copy widgets

Above each article in the Default template, compact action pills expand on hover to reveal **Copy** (Markdown, AI Context, Page URL), **Export** (`.md`, `.txt`, `.json`, Print/PDF), and **Ask AI** (direct prompt links for **ChatGPT**, **Claude**, **Gemini**, **Grok**, **Cursor**, and **GitHub Copilot**):

```json "docmd.config.json"
{
  "layout": {
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true,
      "aiShare": true
    },
    "print": false
  }
}
```

- `copyWidgets.enabled`: disables the entire action row when `false`.
- `copyWidgets.raw` / `context` / `aiShare`: toggles individual menu actions.
- `print`: disabled by default; when `true`, adds a Print/PDF action alongside copy widgets and inside Focus Mode.

## TOC utility dock

On desktop viewports (`> 1240px`) in the Default template, the right-hand TOC rail anchors a bottom utility dock containing:

- **Last updated**: flips in place into a **Recent commits** history list powered by `@docmd/plugin-git`.
- **Edit this page** and **Scroll to top** quick actions.
- **Docked AI prompt bar**: when `cloud.assistant` or `plugins.ai` is active, the assistant docks cleanly at the bottom of the TOC rail and opens upward into a chat popover.

## Keyboard shortcuts

Built-in keyboard navigation works across Default, Classic, and Summer templates and automatically ignores keystrokes while typing inside form inputs or open dialogues:

| Shortcut | Action |
| :--- | :--- |
| <kbd>?</kbd> | Open or close the Keyboard Shortcuts cheat sheet dialogue |
| <kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd> | Open search dialogue |
| <kbd>Cmd/Ctrl</kbd>+<kbd>I</kbd> | Focus or open AI Assistant |
| <kbd>[</kbd> | Toggle sidebar collapse |
| <kbd>T</kbd> | Toggle Light / Dark appearance |
| <kbd>←</kbd> / <kbd>→</kbd> | Navigate to Previous / Next page |
| <kbd>G</kbd> then <kbd>T</kbd> | Scroll to top |
| <kbd>Alt</kbd>+<kbd>F</kbd> | Toggle Focus Mode (when enabled) |
| <kbd>Esc</kbd> | Close active dialogue, menu, or Focus Mode |

## Focus mode

Focus Mode hides sidebars, headers, TOC rails, and floating widgets for distraction-free reading:

```json "docmd.config.json"
{
  "layout": {
    "focusMode": true
  }
}
```

Disabled (`false`) by default. When enabled, a toggle appears in the options menu and <kbd>Alt</kbd>+<kbd>F</kbd> activates Focus Mode with a minimal floating toolbar (Print if enabled, Theme toggle, and Exit).

## Options menu

`layout.optionsMenu` positions global utility controls (**Search**, **Theme Switch**, **Focus Mode**, and **Sponsor**):

```json "docmd.config.json"
{
  "layout": {
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true,
        "focusMode": false,
        "sponsor": "https://github.com/sponsors/docmd-io"
      }
    }
  }
}
```

Valid `position` values: `"header"` (default), `"menubar"`, `"sidebar-top"`, or `"sidebar-bottom"`. If the target zone is disabled, utilities relocate automatically to `"sidebar-top"`.

## Footer region

Choose between `minimal` (single-line bar, default) and `complete` (multi-column directory):

```json "docmd.config.json"
{
  "layout": {
    "footer": {
      "style": "complete",
      "description": "Documentation built with docmd.",
      "copyright": "© 2026 Acme Inc.",
      "branding": true,
      "outputLinks": true,
      "columns": [
        {
          "title": "Community",
          "links": [
            { "text": "GitHub", "url": "https://github.com/docmd-io/docmd", "external": true }
          ]
        }
      ]
    }
  }
}
```

Set `"outputLinks": false` to hide the automatic machine-readable footer pills (`llms.txt`, `OKF`, `Sitemap`, `RSS`).

## Related

::: grids
    ::: grid
        ::: tile "Menubar Configuration" url:"./menubar.md" icon:"panel-top" description:"Configure left links, nested dropdowns, and right icon-only utilities." /:::
    :::
    ::: grid
        ::: tile "Navigation Configuration" url:"./navigation.md" icon:"list-tree" description:"Organise sidebar groups, badges, and breadcrumbs." /:::
    :::
    ::: grid
        ::: tile "Site Banner" url:"./site-banner.md" icon:"megaphone" description:"Place announcement bars and sidebar or TOC card banners." /:::
    :::
:::
