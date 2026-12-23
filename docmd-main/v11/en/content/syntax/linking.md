---
title: "Linking & Referencing"
description: "Write relative Markdown links with automatic URL normalisation, section anchors, external new-tab triggers, and unprocessed raw asset links."
type: reference
---

`docmd` normalises internal Markdown links automatically at build time. Link directly to source `.md` files using relative paths so links work both in your editor and on the compiled site.

## URL normalisation rules

The compiler rewrites relative targets across Markdown prose, buttons, tags, and `navigation.json` into canonical directory routes:

| Input path | Compiled URL | Rule |
| :--- | :--- | :--- |
| `overview.md` | `overview/` | Strips `.md` and appends `/` |
| `overview` | `overview/` | Appends trailing `/` |
| `overview/` | `overview/` | Preserves canonical directory path |
| `release-1.0.md` | `release-1.0/` | Preserves dots inside filenames |
| `localisation/index.md` | `localisation/` | Strips `index` to resolve folder root |
| `../index.md` | `../` | Resolves parent directory root |
| `overview.md#settings` | `overview/#settings` | Preserves hash fragments |
| `api.md?tab=curl` | `api/?tab=curl` | Preserves query parameters |
| `https://example.com` | `https://example.com` | Leaves external URLs untouched |

## Internal document links

Write relative filesystem paths from the current file:

| Target | Syntax example |
| :--- | :--- |
| Sibling page | `[Code Blocks](./code.md)` |
| Subdirectory page | `[API Reference](../../layouts/reference.md)` |
| Directory index | `[Localisation](../../configuration/localisation/index.md)` |
| Parent directory | `[Frontmatter](../frontmatter.md)` |
| Page with query string | `[Installation](../../getting-started/installation.md?tab=pnpm)` |

## Section anchor links

Target specific headings on the same page or another page with `#` fragments:

```markdown
[Jump to protocols](#protocols-and-asset-paths)
[CLI flags](../../reference/cli-commands.md#global-options)
```

::: callout tip "Nested vs GitHub heading IDs" icon:hash
By default (`markdown.headingIds: "nested"`), heading anchors incorporate parent headings to avoid collisions (for example `#setup-configuration`). Set `"markdown": { "headingIds": "github" }` in `docmd.config.json`, or `headingIds: github` in frontmatter, for flat GitHub-compatible slugs.
:::

## External new-tab links

Prefix any URL with `external:` to render `target="_blank" rel="noopener noreferrer"`. The `external:` prefix is stripped from the final `href`:

```markdown
[GitHub Repository](external:https://github.com/docmd-io/docmd)
[Open guide in new tab](external:../../configuration/index.md)
```

## Raw unprocessed asset links

Prefix a target with `raw:` to bypass URL normalisation when linking directly to a downloadable source or manifest file:

```markdown
[Download schema](raw:schema/docmd.schema.json)
```

## Links in containers and navigation

Inline containers (`::: button`, `::: tag`, `::: icon`) accept the same relative paths, `external:`, and `raw:` prefixes:

```markdown
::: button "Quick Start" url:"../../getting-started/quick-start.md" icon:"rocket" /:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"github" /:::
::: tag "v0.11.0" url:"../../release-notes/0-11-0.md" color:"success" /:::
```

In `navigation.json`, set `"external": true` on entries that should open in a new tab:

```json "navigation.json"
[
  { "title": "Configuration", "path": "/configuration/" },
  { "title": "GitHub", "path": "https://github.com/docmd-io/docmd", "external": true }
]
```

## Protocols and asset paths

Standard protocols and static root paths pass through untouched:

- **HTTPS links**: `[docmd Homepage](https://docmd.io)` opens in the current tab unless prefixed with `external:`.
- **Mail links**: `[Support](mailto:help@docmd.io)` opens the reader's email client.
- **Static assets**: `[Download archive](/assets/release.zip)` bypasses Markdown route rewriting.

::: callout tip "Descriptive anchor text" icon:sparkles
Write descriptive link text (`[Configure PWA caching](../../plugins/pwa.md)`) rather than generic labels (`click here`). Descriptive anchors improve screen-reader navigation and give AI agents clear graph edges in `llms.txt` and OKF bundles.
:::

## Related

::: grids
    ::: grid
        ::: tile "Buttons Container" url:"../containers/buttons.md" icon:"mouse-pointer-click" description:"Style internal and external links as prominent action buttons." /:::
    :::
    ::: grid
        ::: tile "Doctor & Link Validation" url:"../../reference/doctor.md" icon:"shield-check" description:"Detect broken internal links and invalid asset references before deploy." /:::
    :::
:::
