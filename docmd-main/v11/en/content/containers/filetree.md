---
title: "Filetree"
description: "Display clean visual directory and project file trees from indented Markdown lists in docmd."
---

The `filetree` container transforms standard indented Markdown lists into visual project structures with folder and file icons, indent guide lines, highlighted entries, and aligned inline comments.

## Container Syntax

```markdown
::: filetree "Project Structure"
- docs/ # Documentation root
  - **index.md** # Home page (highlighted)
  - guides/
    - quickstart.md
    - configuration.md
  - ... # Additional files
- assets/
  - logo.svg
- docmd.config.json # Site manifest
:::
```

## Formatting Rules

| Pattern | Result |
| :--- | :--- |
| Trailing `/` or nested children | Rendered as a folder with a tinted folder icon. |
| `**name**` or `*name*` | Highlights the row with the active template accent color. |
| `# comment` | Renders an aligned muted annotation on the right side of the row. |
| `...` | Renders a subtle placeholder ellipsis row for omitted files. |

## Live Example

::: filetree "Workspace Layout"
- docs/ # Markdown sources
  - **index.md** # Entry point
  - content/
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
  - ... # Additional pages
- assets/
  - logo.svg
- docmd.config.json # Configuration file
:::
