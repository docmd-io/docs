---
title: "Filetree"
description: "Display clean visual directory and project file trees from indented Markdown lists in docmd."
---

The `filetree` container transforms standard indented Markdown lists into visual project structures with folder, code, and document icons, indent guide lines, highlighted entries, and aligned right-side comments.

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

## Options & Formatting Rules

| Pattern / Option | Result |
| :--- | :--- |
| `::: filetree "Title"` | Optional header bar with title (omit the title for a borderless minimal tree). |
| Trailing `/` or nested children | Rendered as a folder with a tinted folder icon. |
| Code extensions (`.ts`, `.js`, `.json`, `.rs`, `.py`, `.yml`, `.css`, etc.) | Rendered with a dedicated code-file icon. |
| `**name**` or `*name*` | Highlights the row with the active template accent colour (works on both files and folders). |
| `# comment` | Renders an aligned muted annotation on the right side of the row. |
| `...` | Renders a subtle ellipsis row indicating omitted sibling files. |

## Live Examples

### Titled Project Tree with Highlights & Annotations

::: filetree "Workspace Layout"
- docs/ # Markdown sources
  - **index.md** # Entry point
  - **content/** # Highlighted folder
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
      - colors.md
  - ... # Additional pages
- assets/
  - logo.svg
- scripts/
  - build.ts # TypeScript helper
- docmd.config.json # Configuration manifest
:::

### Minimal Untitled Tree

::: filetree
- src/
  - index.ts
  - **router.ts** # Main entrypoint
- package.json
- README.md
:::
