---
title: "Playground Plugin"
description: "Configure the built-in @docmd/plugin-playground interactive sandbox, script sourcing security, and conditional asset loading."
type: plugin
---

::: tag "Built-in" color:"success" /::: `@docmd/plugin-playground` turns `::: playground` containers and `playground` / `live` fenced code blocks into editable, browser-runnable JavaScript, HTML, and CSS sandboxes. Client assets load conditionally only on pages that include a playground block.

::: callout tip "Looking for syntax and live demos?" icon:play
See the [Playground Container](../content/containers/playground.md) page for authoring syntax, attributes (`live`, `readonly`, `nocode`, `view`, `src`), keyboard shortcuts, and interactive examples.
:::

## Quick setup

The plugin is bundled and enabled automatically. Override defaults or disable it globally in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "playground": {
      "enabled": true
    }
  }
}
```

## Build-time script sourcing and security

When a playground block uses `src="./path/to/file.js"`, `@docmd/plugin-playground` resolves and embeds the source file at build time:

- **Project-root confinement**: Paths resolve relative to the current Markdown file (or workspace root) and are verified against directory traversal outside the project root.
- **Graceful missing-file handling**: If a referenced file is moved or missing, the playground renders an inline warning notice without crashing the build.
- **Isolated execution**: HTML/CSS previews execute inside sandboxed iframes, while JavaScript runners capture `console.log`, `console.info`, `console.warn`, and `console.error` output into the built-in console pane.

## Client runtime integration

Inside JavaScript playgrounds, snippets can read build-time variables and read/write reactive variables via `window.docmd.var.get()` and `window.docmd.var.set()`.

## Related

::: grids
    ::: grid
        ::: tile "Playground Container" url:"../content/containers/playground.md" icon:"play" description:"Full syntax, live JS/HTML demos, src sourcing, and keyboard shortcuts." /:::
    :::
    ::: grid
        ::: tile "Client Runtime Variables" url:"../variables/runtime-personalisation.md" icon:"braces" description:"Use reactive docmd.var values inside live playgrounds." /:::
    :::
:::
