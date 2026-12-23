---
title: "Diff Viewer"
description: "Render unified and side-by-side line diffs from inline fenced code blocks or project files with interactive view toggling."
type: container
---

The `diff` container computes a deterministic line-by-line diff at build time and renders addition/deletion counts, line numbers, and a client-side **Unified / Split** toggle.

## Live preview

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
    "palette": "indigo",
    "appearance": "system"
  }
}
```
:::

## Syntax

### Inline code blocks

Place two fenced code blocks inside `::: diff` (the first is **Before**, the second is **After**):

````markdown
::: diff title="docmd.config.json" view:unified
```json [Before]
{ "theme": { "name": "sky" } }
```
```json [After]
{ "template": "default", "theme": { "palette": "indigo" } }
```
:::
````

### File-backed diff

Compare two files inside your project root using `before` and `after` (aliases `from` and `to`) with canonical `/:::` self-closing:

```markdown
::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="Theme Config Migration" /:::
```

## Options and attributes

| Attribute | Default | Description |
| :--- | :--- | :--- |
| `title:"..."` | Optional | Header title shown in the top bar (positional quoted string also supported). |
| `view:unified` \| `view:split` | `unified` | Sets the initial view mode; readers can switch interactively. |
| `before` / `after` | None | Relative paths inside the project root for file-backed diffs (aliases `from` / `to`). |
| `beforeLabel` / `afterLabel` | `Before` / `After` | Custom pane labels (or specify `[Label]` on inline code fences). |

## Examples

### Side-by-side split view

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

### File-backed diff

This diff reads two real JSON files directly from the repository at build time:

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "Project-root security confinement" icon:shield-check
File-backed diffs resolve symlinks with `realpathSync` against the project root and block sensitive files (`.env`, private keys, `.git`, `package.json`, and `docmd.config.*`).
:::

## Related

::: grids
    ::: grid
        ::: tile "Code Groups" url:"./code-group.md" icon:"folder-code" description:"Display synced multi-language code blocks side by side in tabs." /:::
    :::
    ::: grid
        ::: tile "Code Blocks" url:"../syntax/code.md" icon:"code" description:"Standard syntax highlighting and fenced code titles." /:::
    :::
:::
