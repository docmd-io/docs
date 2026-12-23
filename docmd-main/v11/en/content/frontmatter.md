---
title: "Frontmatter Reference"
description: "Configure per-page metadata, layouts, blog fields, indexing visibility, and SEO overrides using YAML frontmatter."
type: reference
---

Declare page-level overrides in YAML frontmatter between triple-dash delimiters (`---`) at the top of any Markdown or MDX file. Every key is optional; `docmd` falls back to your global `docmd.config.json` and the page's first `H1` heading when frontmatter is omitted.

## Core metadata

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | First `H1` | Sets the HTML `<title>`, breadcrumbs, search entry, and page heading. |
| `description` | `string` | `seo.defaultDescription` | Meta description for search engines, social cards, `llms.txt`, and OKF manifests. |
| `keywords` | `string[] \| string` | `[]` | Injected into `<meta name="keywords">` and extracted as OKF concept tags. |
| `tags` | `string[] \| string` | `[]` | Tags for OKF knowledge graphs and interactive `::: blogs` filters. |
| `type` | `string` | `"concept"` | Explicit OKF concept classification (for example `guide`, `reference`, `plugin`, `api`). |

::: callout tip "Metadata for search and AI" icon:sparkles
Set explicit `title` and `description` values on every page. Both client-side search and `llms.txt` / OKF manifests rely on them to rank and summarise pages accurately.
:::

## Layout and viewport controls

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `layout` | `string` | `"doc"` | Page shell: `"doc"`, `"article"` (aliases `"blog"`, `"post"`), `"landing"` (aliases `"page"`, `"full"`), `"reference"` (aliases `"api"`, `"api-reference"`), or `"blank"` (aliases `"raw"`, `"none"`, `"no-style"`). |
| `template` | `string` | Global `template` | Override the active template (`default`, `classic`, `summer`, or custom package) for this page. |
| `sidebar` | `boolean` | Layout default | Explicitly show or hide the left navigation sidebar. |
| `toc` | `boolean \| "hidden"` | Layout default | Show or hide the right Table of Contents rail. |
| `pageNavigation` | `boolean` | Global `pageNavigation` | Show or hide previous/next pagination links (alias `prevNext`). |
| `copyWidgets` | `boolean` | Global `copyWidgets` | Show or hide the page Copy Markdown / Ask AI action bar (alias `pageActions`). |
| `footerActions` | `boolean` | `true` | Show or hide the Git history and Edit-this-page actions (alias `git`). |
| `hideTitle` | `boolean` | `false` | Suppresses rendering the automatic frontmatter `H1` title. |
| `titleSeparator` | `string` | Global `titleSeparator` | Custom delimiter between page title and site title (for example `"-"`, `"\|"`). |
| `titleAppend` | `boolean` | `true` | Set `false` to omit the global site title from `<title>` and social cards. |
| `headingIds` | `"nested" \| "github"` | `"nested"` | Overrides `markdown.headingIds` for anchor ID generation on this page. |
| `bodyClass` | `string` | `""` | Appends custom CSS classes to the `<body>` element. |
| `noStyle` | `boolean` | `false` | Legacy alias for `layout: blank`. Pair with `components:` to opt back into specific shell parts. |

## Article and blog fields

Used when `layout: article` (or for any Markdown file under `/blog/` or `/articles/`):

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `date` | `string` | `undefined` | ISO publication date (`"2026-12-23"`) used for chronological sorting and RSS `<pubDate>`. |
| `author` | `string \| object` | `undefined` | Author name or `{ name, role, avatar }`. |
| `authorRole` | `string` | `undefined` | Shorthand role when `author` is a plain string. |
| `authorAvatar` | `string` | `undefined` | Shorthand avatar URL when `author` is a plain string. |
| `cover` | `string` | `undefined` | Hero cover image URL (alias `image`), also rendered on `::: blogs` cards. |
| `excerpt` | `string` | First paragraph | Custom summary shown on `::: blogs` listings and RSS feeds. |
| `readingTime` | `number` | Auto-computed | Explicit reading time in minutes. |
| `featured` | `boolean` | `false` | Flags the post for `::: blogs featured:true /:::`. |
| `draft` | `boolean` | `false` | Excludes the post from `::: blogs` listings and RSS feeds. |
| `listed` | `boolean` | `true` | Set `false` to keep the URL reachable while hiding it from listings. |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | Customises the return link in the article header and rail. |
| `articleList` | `boolean` | `blog.articleList` | Show or hide the left recent-posts rail. |
| `share` | `boolean` | `blog.share` | Show or hide the sticky social share rail. |

## Indexing, SEO, and plugin overrides

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `noindex` | `boolean` | `false` | Excludes the page from search indexing, `sitemap.xml`, `llms.txt`, and OKF bundles. |
| `llms` | `boolean` | `true` | Set `false` to exclude the page from `llms.txt` and `llms-full.txt` only. |
| `okf` | `boolean` | `true` | Set `false` to exclude the page from `/okf/` bundles only. |
| `aiBots` | `boolean` | `seo.aiBots` | Set `false` to emit `noindex` directives for AI crawlers. |
| `image` | `string` | `seo.openGraph.defaultImage` | OpenGraph and Twitter social preview image URL. |
| `canonicalUrl` | `string \| false` | Auto-generated | Custom canonical URL, or `false` to suppress the canonical tag. |
| `ldJson` | `object \| array` | `undefined` | Custom Schema.org JSON-LD injected into `<head>`. |
| `seo` | `object` | `{}` | Page-level overrides for `@docmd/plugin-seo`. |

## Component opt-in for blank pages

When using `layout: blank` (or `noStyle: true`), selectively re-enable shell parts with `components`:

```yaml
---
title: "Custom Landing"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

See [Blank (No-Style) Pages](../layouts/blank.md) for the complete component matrix and `data-i18n` string-replacement mode.

## Related

::: grids
    ::: grid
        ::: tile "Layouts Overview" url:"../layouts/index.md" icon:"layout-template" description:"Explore doc, article, landing, API reference, and blank layouts." /:::
    :::
    ::: grid
        ::: tile "Articles & Blog" url:"../layouts/article.md" icon:"newspaper" description:"Configure global blog defaults, RSS 2.0 feeds, and article metadata." /:::
    :::
    ::: grid
        ::: tile "SEO Plugin" url:"../plugins/seo.md" icon:"search-check" description:"Configure site-wide OpenGraph cards, JSON-LD, and AI bot rules." /:::
    :::
:::
