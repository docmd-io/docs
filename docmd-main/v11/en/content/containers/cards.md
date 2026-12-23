---
title: "Cards"
description: "Organise information into framed, visually distinct containers for feature grids and landing pages in docmd."
---

Cards encapsulate related content into a distinct, bordered frame with an optional header, providing clear visual hierarchy across your documentation pages.

## Container Syntax

```markdown
::: card [title:"Header Title"] [icon:icon_name] # Card container opener
Content block supporting Markdown, code snippets, buttons, and callouts...
::: /card # Explicit closing tag
```

## Features & Supported Attributes

| Parameter / Property | Type | Description |
| :--- | :--- | :--- |
| **Title** | `"String"` \| `title:"..."` | Optional header title displayed at the top of the card frame (positional 1st parameter or `title:"..."`). |
| **Iconography** | `icon:NAME` | Optional. Injects a [Lucide](external:https://lucide.dev/icons) icon next to the header title text. |
| **Markdown Content** | Free Text | Supports arbitrary Markdown elements, code blocks, lists, buttons, and nested containers. |


## Usage Examples

### Feature Highlight Card

Use a card to frame a single technical capability with an explicit title and icon:

```markdown
::: card title:"Asynchronous Generation" icon:zap
The core engine uses a non-blocking I/O pipeline, compiling thousands of pages in milliseconds.
::: /card
```

::: card "Asynchronous Generation" icon:zap
The core engine uses a non-blocking I/O pipeline, compiling thousands of pages in milliseconds.
:::

### Card with Action Button

Cards combine prose, inline code, lists, and action buttons into a self-contained call-to-action panel:

```markdown
::: card title:"Localisation" icon:languages
Compile translated documentation trees from one `docmd.config.json` with automatic language switching and locale-aware search.

::: button "Localisation Guide" ../../configuration/localisation/index.md /:::
::: /card
```

::: card title:"Localisation" icon:languages
Compile translated documentation trees from one `docmd.config.json` with automatic language switching and locale-aware search.

::: button "Localisation Guide" ../../configuration/localisation/index.md /:::
::: /card

### Multi-Column Layout

Wrap multiple cards inside a `grids` container for a responsive multi-column layout:

```markdown
::: grids
    ::: grid
        ::: card title:"Primary Node"
        Configuration options for master instances.
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Secondary Node"
        Configuration options for replica instances.
        ::: /card
    ::: /grid
::: /grids
```

::: grids
    ::: grid
        ::: card "Primary Node"
        Configuration options for master instances.
        ::: /card
    ::: /grid
    ::: grid
        ::: card "Secondary Node"
        Configuration options for replica instances.
        ::: /card
    ::: /grid
::: /grids