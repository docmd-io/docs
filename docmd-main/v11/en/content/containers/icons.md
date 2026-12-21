---
title: "Icons"
description: "Insert inline or standalone Lucide and Iconify SVG icons that scale with surrounding text, with optional colour, size, and links."
---

The `icon` container renders crisp SVG icons directly inside sentences, headings, tables, lists, callouts, and banners. Icons automatically inherit the surrounding text size (`1em`) and colour unless overridden.

## Container Syntax

```markdown
::: icon <name> [color:VALUE] [size:VALUE] [url:[external:]address] [title:"Label"] [stroke:NUMBER] /:::
```

When placed on its own line, the closing `:::` is optional. When placed inline inside a sentence or table cell, close with `/:::` (or `::: /icon`).

## Features & Supported Attributes

| Parameter / Property | Type | Description |
| :--- | :--- | :--- |
| **Icon Name** | `name` \| `icon:NAME` | Any built-in [Lucide](external:https://lucide.dev/icons) icon name (e.g. `rocket`, `check`, `github`) or `iconify:prefix:name` when `@docmd/plugin-iconify` is enabled. |
| **Colour** | `color:VALUE` | Semantic preset (`success`, `warning`, `danger`, `error`, `info`, `primary`, `muted`) or any safe CSS colour (hex, `rgb()`, `hsl()`, `oklch()`, `var()`). |
| **Size** | `size:VALUE` | Preset (`xs`, `sm`, `md`, `lg`, `xl`) or explicit CSS length (`1.2em`, `18px`, `1.5rem`). Defaults to `1em` to match surrounding text. |
| **Hyperlink URL** | `url:URL` | Wraps the icon in a link. Prefix with `external:` to open in a new browser tab. |
| **Accessible Label** | `title:"..."` | Adds `role="img"`, `aria-label`, and `title`. Decorative icons without `title` render with `aria-hidden="true"`. |
| **Stroke Width** | `stroke:NUMBER` | Optional SVG stroke width for Lucide icons (defaults to `2`). |

## Usage Examples

### Inline Icons in Prose

Icons sit naturally on the text baseline and match the surrounding font size:

```markdown
Build status: ::: icon check-circle color:success /::: Passing, ::: icon alert-triangle color:warning /::: 2 warnings, ::: icon x-circle color:danger /::: 0 errors.
```

Build status: ::: icon check-circle color:success /::: Passing, ::: icon alert-triangle color:warning /::: 2 warnings, ::: icon x-circle color:danger /::: 0 errors.

### Status Icons in Tables

Use inline icons in comparison and feature matrices instead of inconsistent platform emojis:

```markdown
| Capability | Status |
| :--- | :---: |
| Static HTML output | ::: icon check color:success /::: Supported |
| Partial migration | ::: icon alert-triangle color:warning /::: Manual |
| Framework lock-in | ::: icon x color:danger /::: None |
```

| Capability | Status |
| :--- | :---: |
| Static HTML output | ::: icon check color:success /::: Supported |
| Partial migration | ::: icon alert-triangle color:warning /::: Manual |
| Framework lock-in | ::: icon x color:danger /::: None |

### Custom Sizes & Colours

```markdown
::: icon sparkles color:primary size:sm /:::
::: icon sparkles color:#8b5cf6 size:md /:::
::: icon sparkles color:#f59e0b size:lg /:::
::: icon sparkles color:#10b981 size:xl /:::
```

::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::

### Linked Icons

Combine `url:` and `title:` to turn an icon into an accessible link:

```markdown
Explore the repository ::: icon github url:external:https://github.com/docmd-io/docmd title:"docmd on GitHub" /::: or browse the docs ::: icon book-open url:/getting-started/installation title:"Installation" /:::.
```

Explore the repository ::: icon github url:external:https://github.com/docmd-io/docmd title:"docmd on GitHub" /::: or browse the docs ::: icon book-open url:/getting-started/installation title:"Installation" /:::.

### Banners & Iconify Sets

Inline `::: icon ... /:::` also works inside `layout.banners` content strings, and supports any [Iconify](../../plugins/iconify.md) set when `@docmd/plugin-iconify` is enabled:

```markdown
::: icon iconify:solar:bolt-bold-duotone color:warning size:lg /:::
```

::: icon iconify:solar:bolt-bold-duotone color:warning size:lg /:::
