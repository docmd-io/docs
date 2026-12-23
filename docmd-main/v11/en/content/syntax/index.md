---
title: "Markdown Syntax"
description: "Standard CommonMark and GitHub Flavored Markdown primitives supported natively by docmd, including interactive table lightboxes."
type: reference
---

`docmd` parses standard CommonMark and GitHub Flavored Markdown (GFM) out of the box. Every formatting primitive compiles to clean, semantic HTML that renders cleanly across all templates and extracts reliably into `llms.txt`.

## Typography primitives

| Style | Syntax | Rendered |
| :--- | :--- | :--- |
| Bold | `**bold text**` | **bold text** |
| Italic | `*italic text*` | *italic text* |
| Strikethrough | `~~deleted~~` | ~~deleted~~ |
| Inline code | `` `docmd build` `` | `docmd build` |
| Keyboard key | `<kbd>⌘</kbd> + <kbd>K</kbd>` | <kbd>⌘</kbd> + <kbd>K</kbd> |

## Heading hierarchy

Frontmatter `title` renders the page `H1`. Start document sections at `##` (`H2`) and nest subsections under `###` (`H3`). Headings `H2` through `H4` populate the right-hand Table of Contents automatically.

```markdown
## Major section

### Subsection

#### Supporting detail
```

Keep headings plain and descriptive without embedded code snippets so the Table of Contents remains scannable.

## Lists

Standard unordered and ordered lists support nesting and embedded code blocks:

```markdown
- First item
  - Nested detail
- Second item

1. Run `docmd build`
2. Verify with `docmd doctor`
```

## Blockquotes

Prefix lines with `>` for quotations or short editorial notes:

> Documentation is easiest to maintain when it lives next to the code it describes.

For structured notices (`info`, `tip`, `warning`, `danger`), use the [Callouts container](../containers/callouts.md).

## Tables

GFM pipe tables support left (`:---`), centre (`:---:`), and right (`---:`) alignment:

```markdown
| Engine | Runtime | Default |
| :--- | :--- | :---: |
| `js` | Node.js built-ins | Yes |
| `rust` | NAPI-RS native binary | No |
| `python` | Python 3.8+ worker | No |
```

### Interactive table lightbox

Wide tables wrap automatically in a horizontally scrollable container and display an expand trigger. Clicking the expand button opens the table in a full-viewport modal so readers can inspect dense matrices without horizontal cramping.

## Raw HTML integration

Standard HTML blocks render directly inside Markdown by default (`security.html: "allow"`). You can tighten or strip raw HTML site-wide via the [Security configuration](../../configuration/security.md).

## Related

::: grids
    ::: grid
        ::: tile "Code Blocks" url:"./code.md" icon:"code" description:"Syntax highlighting, titles, and copy controls." /:::
    :::
    ::: grid
        ::: tile "Images" url:"./images.md" icon:"image" description:"Sizing, alignment, shadows, galleries, and lightbox zoom." /:::
    :::
    ::: grid
        ::: tile "Linking" url:"./linking.md" icon:"link" description:"URL normalisation, section anchors, external:, and raw: prefixes." /:::
    :::
    ::: grid
        ::: tile "Advanced Formatting" url:"./advanced.md" icon:"sparkles" description:"Task lists, element attributes, footnotes, and abbreviations." /:::
    :::
:::
