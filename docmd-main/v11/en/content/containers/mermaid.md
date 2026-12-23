---
title: "Mermaid Diagrams"
description: "Author flowcharts, sequence diagrams, and architecture maps using the ::: mermaid container or standard GFM code fences."
type: container
---

`docmd` renders Mermaid diagrams natively via the built-in `@docmd/plugin-mermaid`. Choose between the `::: mermaid` container for per-diagram titles, alignment, and zoom controls, or standard fenced `mermaid` blocks for universal GitHub Markdown compatibility.

## Live preview

::: mermaid title:"OAuth2 Token Flow" icon:shield-check align:center zoom:true
sequenceDiagram
    autonumber
    Client->>AuthServer: POST /token
    AuthServer-->>Client: 200 OK (Access Token)
::: /mermaid

## Syntax

### Mermaid container

```markdown
::: mermaid title:"Build Pipeline" icon:"refresh-cw" align:center zoom:true
graph TD
    A[Markdown] --> B[Parser]
    B --> C[Templates]
    C --> D[Static Site]
::: /mermaid
```

### Standard fenced code block

Standard GFM fences render identically using your global `plugins.mermaid` defaults and stay portable across GitHub and IDE previewers:

````markdown
```mermaid
graph LR
    A[Source] --> B[docmd build] --> C[site/]
```
````

## Options and attributes

| Attribute | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `""` | Header title rendered above the diagram. |
| `icon` | `string` | `""` | Lucide or Iconify icon shown beside the title. |
| `align` | `"left" \| "center" \| "right"` | `"center"` | Horizontal alignment inside the content column. |
| `zoom` | `boolean` | `true` | Enables interactive pan and zoom controls. |
| `download` | `boolean` | `false` | Displays a download button to save the rendered SVG. |
| `theme` | `string` | Auto | Per-diagram theme override (`default`, `dark`, `forest`, `neutral`). |

## Global defaults

Configure site-wide light/dark Mermaid themes and chunking behaviour under `plugins.mermaid` in `docmd.config.json`. Mermaid scripts load conditionally only on pages that contain a diagram.

## Related

::: grids
    ::: grid
        ::: tile "Mermaid Plugin Reference" url:"../../plugins/mermaid.md" icon:"git-branch" description:"Global plugin configuration, ESM chunking, and offline bundle options." /:::
    :::
    ::: grid
        ::: tile "Interactive Playground" url:"./playground.md" icon:"play" description:"Run interactive JS, HTML, and CSS examples inline." /:::
    :::
:::
