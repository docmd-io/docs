---
title: "Diff Viewer"
description: "Render interactive unified and side-by-side line diffs from inline code blocks or project files in docmd."
---

The `diff` container computes a deterministic line-by-line diff at build time and renders it with addition/deletion counts, line numbers, and a client-side **Unified / Split** view toggle.

## Container Syntax

### Inline Code Blocks

Place two fenced code blocks inside `::: diff` (first block is **Before**, second block is **After**):

````markdown
::: diff title="docmd.config.json" view:unified
```json [Before]
{ "theme": { "name": "sky" } }
```
```json [After]
{ "template": "default", "theme": { "palette": "ocean" } }
```
:::
````

### File-Backed Diff

Compare two files inside your project root using `before` and `after` (aliases `from` and `to`):

```markdown
::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="Theme Config Migration" /:::
```

## Options & Attributes

| Attribute | Default | Description |
| :--- | :--- | :--- |
| `title:"..."` | Optional | Header title displayed in the top bar (positional quoted string also supported). |
| `view:unified` \| `view:split` | `unified` | Sets the initial layout mode. Readers can toggle between Unified and Split interactively. |
| `before` / `after` | None | Relative file paths inside the project root for file-backed diffs (aliases: `from` / `to`). |
| ```` ```lang [Label] ```` | `Before` / `After` | Custom pane labels shown in Split mode headers. |

## Live Examples

### Unified View (Default)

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

### Side-by-Side Split View (`view:split`)

::: diff title="Navigation Handler" view:split
```ts [Before]
export function navigate(url: string) {
  window.location.href = url;
}
```
```ts [After]
export async function navigate(url: string) {
  if (isSameProject(url)) return swapDom(url);
  window.location.assign(url);
}
```
:::

### Live File-Backed Diff (`before` & `after`)

This diff reads two real JSON snippet files directly from the repository at build time:

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "Project-Root Security Confinement" icon:shield-check
File-backed diffs strictly validate `before` and `after` paths against the project root with symlink resolution (`realpathSync`) and block secret or sensitive project files (`.env`, private keys, `.git`, `package.json`, and `docmd.config.*`).
:::
