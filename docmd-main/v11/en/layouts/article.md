---
title: "Article & Blog Layout"
description: "Editorial reading column with automatic reading time, author metadata, tags, and cover images."
---

Use `layout: article` (or alias `layout: blog`) for guides, engineering posts, and announcements. By default it hides both the left sidebar and right TOC, centers your prose in a calm reading column, and renders structured header metadata automatically.

```yaml
---
title: "Shipping Zero-Config Semantic Search"
description: "How we built hybrid lexical + vector search directly into the static bundle."
layout: article
date: "2026-12-10"
author: "Ada Lovelace"
authorRole: "Core Maintainer"
tags: ["Search", "Engineering"]
cover: "/assets/images/search-cover.webp"
---
```

## Supported Article Frontmatter

| Field | Type | Description |
| :--- | :--- | :--- |
| `layout` | `"article"` \| `"blog"` | Activates editorial article layout and registers the page for `::: blogs`. |
| `date` | `string` | ISO publication date (e.g. `2026-12-10`), used for sorting newest or oldest first. |
| `author` | `string` \| `object` | Author name or `{ name, role, avatar }`. |
| `tags` | `string[]` | Topic tags shown in the article header and interactive `::: blogs` filter chips. |
| `cover` | `string` | Optional hero banner image (also used in `::: blogs` grid cards). |
| `excerpt` | `string` | Custom card summary; auto-extracted from the first paragraph when omitted. |
| `readingTime` | `number` | Minutes to read; auto-computed from word count when omitted. |
| `draft` | `boolean` | Set `true` to exclude the post from `::: blogs` listings. |

## Listing Articles Anywhere

Drop `::: blogs /:::` into any page (such as `/blog/index.md`) to display your articles in a responsive tile grid or clean list with tag filtering and pagination. See the [Blogs & Articles Container](/content/containers/blogs) or browse our live [Blog](/blog/).

## Global Blog Config & Automatic RSS Feed

Configure blog defaults globally under `blog` in `docmd.config.json` (any frontmatter key on an individual article overrides these defaults):

```json "docmd.config.json"
{
  "blog": {
    "title": "My Docs Blog",
    "description": "Engineering notes and product updates.",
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

Whenever your site contains one or more articles, `docmd` automatically generates a valid RSS 2.0 feed at `/blog/feed.xml`, injects the `<link rel="alternate" type="application/rss+xml">` discovery tag in `<head>`, and displays an **RSS** link in the footer alongside `llms.txt`, `OKF`, and `Sitemap`.
