---
title: "Advanced Markdown Syntax"
description: "Use task lists, emoji shortcodes, custom element attributes, footnotes, definition lists, and global abbreviations in docmd."
type: reference
---

Beyond CommonMark and tables, `docmd` enables GitHub Flavored Markdown extensions and safe element attribute blocks so you can enrich technical writing without dropping into raw HTML.

## Task lists

Track checklists and migration steps with `[ ]` and `[x]`:

```markdown
- [x] Run `docmd build`
- [x] Verify output with `docmd doctor`
- [ ] Publish static `site/` directory
```

- [x] Run `docmd build`
- [x] Verify output with `docmd doctor`
- [ ] Publish static `site/` directory

## Inline emoji shortcodes

Standard emoji shortcodes render inline within prose:

```markdown
Shipping fast docs :rocket: with zero runtime bloat :sparkles:
```

Shipping fast docs :rocket: with zero runtime bloat :sparkles:

For crisp UI iconography that inherits text colour and size, prefer the [Icons container](../containers/icons.md).

## Custom element attributes

Attach identifiers, utility classes, or accessible attributes to headings, images, and links using `{ }` notation. For security, `docmd` allows `id`, `class`, `target`, `rel`, `title`, `alt`, `width`, `height`, `loading`, `decoding`, `data-*`, and `aria-*` attributes.

### Element identifiers

Assign an explicit anchor ID to any heading:

```markdown
## Performance benchmarks {#benchmarks-2026}
```

### CSS utility classes

Apply styling classes directly in Markdown:

```markdown
![Centred diagram](/assets/diagram.webp){.size-medium .align-centre}
```

### Button-styled links

Style any standard Markdown link as a button with `.docmd-button`:

```markdown
[Download latest release](#download){.docmd-button}
```

## Footnotes

Add citations or side notes anywhere in prose; `docmd` collects and numbers them at the bottom of the page automatically:

```markdown
The build pipeline writes incremental fingerprints to `.docmd/`.[^1]

[^1]: Delete `.docmd/` or pass `--no-cache` to force a full cold rebuild.
```

The build pipeline writes incremental fingerprints to `.docmd/`.[^1]

[^1]: Delete `.docmd/` or pass `--no-cache` to force a full cold rebuild.

## Definition lists

Format glossaries and short property explanations with a colon-indented definition line:

```markdown
Frontmatter
: YAML metadata declared between `---` lines at the top of a Markdown file.

Workspace
: A multi-project root configuration that compiles several sites into one output folder.
```

Frontmatter
: YAML metadata declared between `---` lines at the top of a Markdown file.

Workspace
: A multi-project root configuration that compiles several sites into one output folder.

## Global abbreviations

Define an abbreviation once anywhere in a page; every occurrence renders an accessible `<abbr>` tooltip:

```markdown
*[SPA]: Single Page Application
The docmd router provides an SPA reading experience over static HTML.
```

*[SPA]: Single Page Application
The docmd router provides an SPA reading experience over static HTML.

## Related

::: grids
    ::: grid
        ::: tile "Containers Directory" url:"../containers/index.md" icon:"blocks" description:"Explore all built-in structured Markdown containers." /:::
    :::
    ::: grid
        ::: tile "MDX Components" url:"../mdx.md" icon:"component" description:"Write JSX components and sandboxed expressions inside .md and .mdx files." /:::
    :::
:::
