---
title: "Contenedor de Blogs y Articulos"
description: "Inserta cuadriculas y listas de articulos dinamicas con filtro de etiquetas y paginacion usando ::: blogs."
---

The `::: blogs` container (alias `::: articles`) queries articles across your site at build time and renders them as a responsive Preview Tile grid or clean editorial list, complete with interactive client-side tag filtering and pagination.

## Quick Usage

```markdown
::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## Live Grid Preview

Here is a live `::: blogs` container pulling directly from this documentation site's `/blog/` articles:

::: blogs view:grid limit:4 cols:2 filter:true /:::

## Live List Preview

Switch to `view:list` for compact changelog-style or editorial lists, optionally scoped to specific tags:

```markdown
::: blogs view:list limit:3 tags:"AI" filter:false /:::
```

::: blogs view:list limit:3 tags:"AI" filter:false /:::

## Configuration Options

| Attribute | Values | Default | Description |
| :--- | :--- | :--- | :--- |
| `view` | `grid` \| `list` | `grid` | Renders Preview Tile cards (`grid`) or clean editorial rows (`list`). |
| `cols` | `2` \| `3` | `2` | Number of columns in `grid` mode (responsive on smaller screens). |
| `limit` | `number` | `6` | Articles shown per page (`0` disables pagination and shows all). |
| `filter` | `true` \| `false` | `true` | Shows interactive tag filter chips above the collection when 2+ tags exist. |
| `tags` | `"AI,Release"` | *(all)* | Pre-filters the collection to articles matching any listed tag. |
| `dir` | `"/blog"` | *(all)* | Restricts matching articles to a specific directory prefix. |
| `sort` | `newest` \| `oldest` \| `title` | `newest` | Controls sort order using frontmatter `date` or `title`. |
| `show` | `"image,date,author,tags,excerpt,readingTime"` | *(all)* | Explicitly choose which metadata fields appear on cards. |
| `hide` | `"image,author"` | *(none)* | Hide specific fields without rewriting the full `show` list. |
| `featured` | `true` \| `false` | `false` | Show only articles with `featured: true` in frontmatter. |
| `empty` | `"No posts yet."` | *(default)* | Custom fallback message when zero articles match. |

::: callout tip "Which Pages Are Collected?" icon:sparkles
`::: blogs` automatically collects any non-draft page with `layout: article` (or `layout: blog`) or placed inside `/blog/` or `/articles/`. Set `draft: true` or `listed: false` in frontmatter to exclude a page.
:::
