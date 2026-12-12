---
title: "Diff Viewer"
description: "Render interactive unified and side-by-side line diffs from inline code blocks or project files in docmd."
---

The `diff` container computes a deterministic line-by-line diff at build time and renders it with addition/deletion counts, line numbers, and a client-side **Unified / Split** view switcher.

## Container Syntax

### Inline Code Blocks

Place two fenced code blocks inside `::: diff` (first block is **Before**, second block is **After**):

````markdown
::: diff title="docmd.config.json" [view:split]
```json [Before]
{ "theme": { "name": "sky" } }
```
```json [After]
{ "template": "default", "theme": { "palette": "ocean" } }
```
:::
````

### File-Backed Diff

Compare two files inside your project root using `before` and `after` (or `from` and `to`):

```markdown
::: diff before="./examples/v10.config.json" after="./examples/v11.config.json" title="Config Migration" /:::
```

## Features & Attributes

| Attribute | Description |
| :--- | :--- |
| `title:"..."` | Optional header title displayed above the diff viewer. |
| `before` / `after` | Relative file paths inside the project root for file-backed diffs (aliases: `from` / `to`). |
| `view:unified` \| `view:split` | Sets the initial view mode. Defaults to `unified`; readers can toggle between Unified and Split anytime. |

## Live Example

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "My Docs",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "My Docs",
  "template": "default",
  "theme": {
    "palette": "ocean",
    "appearance": "light"
  }
}
```
:::

::: callout info "Project-Root Security Confinement" icon:shield-check
File-backed diffs strictly validate `before` and `after` paths against the project root with symlink resolution (`realpathSync`) and block secret or sensitive project files (`.env`, private keys, `.git`, `package.json`, and `docmd.config.*`).
:::
