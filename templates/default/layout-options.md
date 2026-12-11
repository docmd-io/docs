---
title: "Layout Options"
description: "Structural layout switches supported by the Default template."
---

# Layout Options

Control every structural region of the Default template under `layout` in `docmd.config.json`.

## Structural Controls

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `layout.header.enabled` | `boolean` | `true` | Sticky translucent top header bar |
| `layout.sidebar.enabled` | `boolean` | `true` | Left navigation sidebar rail |
| `layout.sidebar.collapsible` | `boolean` | `true` | Adds sidebar collapse toggle button |
| `layout.sidebar.defaultCollapsed` | `boolean` | `false` | Starts with sidebar collapsed on desktop |
| `layout.menubar.enabled` | `boolean` | `false` | Optional top or header navigation menubar |
| `layout.menubar.position` | `"top" \| "header"` | `"top"` | Placement of the menubar |
| `layout.breadcrumbs` | `boolean` | `true` | Hierarchical breadcrumb trail above H1 |
| `layout.copyWidgets.enabled` | `boolean` | `true` | Copy Markdown / Copy Context pill buttons |
| `layout.focusMode` | `boolean` | `false` | Distraction-free reading mode toggle (`Alt+F`) |
| `layout.print` | `boolean` | `false` | Dedicated print action button and print stylesheet |
| `layout.spa` | `boolean` | `true` | Scoped instant SPA navigation within same project/template |
| `layout.footer.style` | `"minimal" \| "complete"` | `"minimal"` | Compact copyright line or multi-column footer |

## Options Menu & Switcher Placement

| Component | Supported Positions | Config Path |
| :--- | :--- | :--- |
| Options menu (Search, Theme, Sponsor) | `"header"`, `"sidebar-top"`, `"sidebar-bottom"` | `layout.optionsMenu.position` |
| Project switcher | `"sidebar-top"`, `"sidebar-bottom"`, `"options-menu"` | `workspace.switcher.position` |
| Version dropdown | `"sidebar-top"`, `"sidebar-bottom"` | `versions.position` |
| Language switcher | `"sidebar-top"`, `"sidebar-bottom"` | `i18n.position` |
| Announcement banners | `"top"`, `"sidebar-top"`, `"sidebar-bottom"`, `"toc-top"`, `"toc-bottom"` | `layout.banners.<slot>` |

