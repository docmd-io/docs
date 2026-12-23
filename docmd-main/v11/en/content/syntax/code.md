---
title: "Code Blocks & Highlighting"
description: "Render syntax-highlighted fenced code blocks with file titles, line clarity, and one-click copy buttons using lite-hl."
type: reference
---

`docmd` highlights fenced code blocks at build time using `lite-hl` with zero runtime JavaScript required for syntax colouring. Pages without code blocks skip loading highlight stylesheets automatically.

## Syntax highlighting

Add a language identifier immediately after the opening triple backticks:

````markdown
```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```
````

```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```

Always specify an explicit language tag rather than leaving fences untagged so both `lite-hl` and `llms.txt` tokenise snippets accurately.

## Code block titles

Add a double-quoted filename after the language identifier to display a title header bar above the block:

````markdown
```json "docmd.config.json"
{
  "title": "My Documentation",
  "src": "docs"
}
```
````

```json "docmd.config.json"
{
  "title": "My Documentation",
  "src": "docs"
}
```

## Supported languages

`lite-hl` supports common programming, web, shell, and data languages out of the box:

- **Programming**: `javascript`, `typescript`, `python`, `rust`, `go`, `ruby`, `csharp`, `c`, `cpp`, `java`, `php`, `swift`, `kotlin`
- **Web and markup**: `html`, `css`, `scss`, `xml`, `markdown`, `jsx`, `tsx`
- **Data and shell**: `json`, `jsonc`, `yaml`, `toml`, `bash`, `sh`, `powershell`, `dockerfile`, `sql`, `graphql`, `diff`
- **Diagrams and specs**: `mermaid`, `openapi`

## Copy buttons and highlight themes

Copy buttons are enabled by default (`copyCode: true` or `layout.copyCode: true`). Disable syntax highlighting globally with `theme.codeHighlight: false` in `docmd.config.json`.

## Related

::: grids
    ::: grid
        ::: tile "Code Groups" url:"../containers/code-group.md" icon:"folder-code" description:"Create synced multi-language and package-manager code tabs." /:::
    :::
    ::: grid
        ::: tile "Diff Viewer" url:"../containers/diff.md" icon:"git-compare" description:"Display unified or side-by-side inline and file-backed diffs." /:::
    :::
    ::: grid
        ::: tile "Interactive Playground" url:"../containers/playground.md" icon:"play" description:"Turn JS, HTML, and CSS snippets into live runnable sandboxes." /:::
    :::
:::
