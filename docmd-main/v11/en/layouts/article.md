---
title: "Articles, Blog & RSS"
description: "Publish engineering blog posts and announcements alongside your docs with layout: article, global blog config, and automatic RSS 2.0 feeds."
type: guide
---

Use `layout: article` (aliases `blog`, `post`) to publish long-form guides, release announcements, and engineering posts inside any `docmd` site. By default, article layout hides the docs sidebar and right TOC, centres prose in an editorial reading column, displays a left recent-posts rail and sticky share bar, and generates an RSS 2.0 feed automatically.

## Article discovery and frontmatter

`docmd` registers a page as a blog article whenever either condition holds:

- Its frontmatter sets `layout: article` (or `blog` / `post`).
- The file lives inside `/blog/` or `/articles/` (excluding `index.md`).

Set `draft: true` or `listed: false` to omit a post from listings and feeds.

```yaml
---
title: "Shipping Offline Multilingual Vector Search"
description: "How docmd indexes 200+ languages in 22 MB to 93 MB with zero external vector database."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Core Maintainer"
tags: ["Search", "Engineering"]
cover: "/assets/images/blog/semantic-search.webp"
---
```

### Supported article frontmatter

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `layout` | `"article" \| "blog" \| "post"` | - | Activates editorial article layout and registers the post. |
| `date` | `string` | `undefined` | ISO publication date (`YYYY-MM-DD`) used for sorting and RSS `<pubDate>`. |
| `author` | `string \| object` | `undefined` | Author name or `{ name, role?, avatar? }`. |
| `authorRole` / `authorAvatar` | `string` | `undefined` | Shorthand strings when `author` is a plain string. |
| `tags` | `string[] \| string` | `[]` | Topic chips displayed in the header and interactive `::: blogs` filters. |
| `cover` | `string` | `undefined` | Hero cover image URL (alias `image`), also rendered on `::: blogs` cards. |
| `excerpt` | `string` | First paragraph | Summary text for listings and RSS `<description>`. |
| `readingTime` | `number` | Auto-computed | Explicit reading time in minutes. |
| `featured` | `boolean` | `false` | Marks the article for `::: blogs featured:true /:::`. |
| `draft` | `boolean` | `false` | Excludes the article from listings and RSS output. |
| `listed` | `boolean` | `true` | Keeps the page reachable by direct URL without listing it. |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | Customises the back navigation link. |
| `articleList` | `boolean` | `blog.articleList` | Toggle the left recent-posts rail on this post. |
| `share` | `boolean` | `blog.share` | Toggle the sticky social share rail on this post. |

## Global blog configuration

Configure site-wide blog and RSS defaults under top-level `blog` in `docmd.config.json`:

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Architecture notes, migrations, and release deep dives.",
    "path": "/blog",
    "rss": true,
    "rssInFooter": true,
    "railLimit": 12,
    "share": true,
    "articleList": true,
    "pageNavigation": true
  }
}
```

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Enables article discovery and RSS feed generation. |
| `title` | `string` | `"<title> Blog"` | RSS channel `<title>`. |
| `description` | `string` | `""` | RSS channel `<description>`. |
| `path` | `string` | `"/blog"` | Base URL path for the blog index and `feed.xml`. |
| `rss` | `boolean` | `true` | Emits an RSS 2.0 + Atom self-link feed at `<path>/feed.xml` (up to 50 latest posts) and `<link rel="alternate" type="application/rss+xml">` in `<head>`. |
| `rssInFooter` | `boolean` | `true` | Shows an **RSS** link in the footer output pills alongside `llms.txt`, `OKF`, and `Sitemap`. |
| `railLimit` | `number` | `12` | Maximum posts displayed in the left article rail. |
| `share` | `boolean` | `true` | Enables the sticky share rail (Copy link, X, LinkedIn, Reddit, Hacker News, Email). |
| `articleList` | `boolean` | `true` | Shows the left recent-posts rail on desktop viewports. |
| `pageNavigation` | `boolean` | `true` | Renders chronological **Newer post** / **Older post** navigation at the bottom. |

## Building a blog index page

Create `blog/index.md` using `layout: landing` paired with the `::: blogs` container:

```markdown
---
title: "Blog"
description: "Engineering guides and product updates."
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## Related

::: grids
    ::: grid
        ::: tile "Blogs & Articles Container" url:"../content/containers/blogs.md" icon:"layout-grid" description:"Configure grid/list views, pagination, tag filters, and sorting." /:::
    :::
    ::: grid
        ::: tile "docmd Blog" url:"../blog/index.md" icon:"newspaper" description:"Browse live examples using layout: article and automatic RSS." /:::
    :::
:::
