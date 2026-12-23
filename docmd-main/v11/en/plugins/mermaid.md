---
title: "Mermaid Plugin"
description: "Configure global Mermaid diagram themes, conditional ESM loading, and offline IIFE bundles via @docmd/plugin-mermaid."
type: plugin
---

::: tag "Built-in" color:"success" /::: `@docmd/plugin-mermaid` compiles both `::: mermaid` containers and standard `mermaid` fenced code blocks into interactive SVG diagrams with automatic light/dark theme switching.

::: callout tip "Looking for diagram syntax and examples?" icon:git-branch
See the [Mermaid Diagrams Container](../content/containers/mermaid.md) page for container syntax, GFM fenced blocks, and live flowchart and sequence examples.
:::

## Quick setup

Mermaid is bundled and enabled automatically. Configure site-wide defaults in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "mermaid": {
      "theme": "default",
      "darkTheme": "dark",
      "zoom": true
    }
  }
}
```

## Options reference

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Enables or disables Mermaid processing globally. |
| `theme` | `string` | `"default"` | Light-mode Mermaid theme (`default`, `neutral`, `forest`, `base`). |
| `darkTheme` | `string` | `"dark"` | Dark-mode Mermaid theme applied automatically when `data-theme="dark"`. |
| `zoom` | `boolean` | `true` | Enables interactive pan and zoom controls by default. |

## Conditional chunking and offline mode

- **Zero overhead on non-diagram pages**: Mermaid runtime scripts are injected only on pages that contain at least one diagram.
- **Code-split ESM loading**: Production builds load modular ESM Mermaid chunks on demand.
- **Offline builds (`--offline`)**: When building with `docmd build --offline`, `@docmd/plugin-mermaid` bundles a self-contained local IIFE script so diagrams render without network access.

## Related

::: grids
    ::: grid
        ::: tile "Mermaid Diagrams Container" url:"../content/containers/mermaid.md" icon:"git-branch" description:"Container attributes, GFM code block fallback, and live examples." /:::
    :::
    ::: grid
        ::: tile "CLI Build Flags" url:"../reference/cli-commands.md" icon:"terminal" description:"Learn about --offline builds and asset bundling." /:::
    :::
:::
