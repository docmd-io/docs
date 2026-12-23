---
title: "Launching a technical blog and RSS feed alongside your docs"
description: "Publish engineering articles, release changelogs, tag filters, share rails, and an automatic RSS 2.0 feed inside your existing docmd project."
layout: article
date: "2026-12-05"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Blog", "Layouts"]
cover: "/assets/images/blog/docs-blog-and-rss.webp"
backLabel: "Back to Blog"
---

Keeping an engineering blog on a separate CMS creates instant friction: writers have to learn a second editor, code snippets lose syntax highlighting parity, and readers cannot search docs and announcements together. In `docmd` v0.11, blogs and RSS 2.0 feeds are built straight into the core compiler.

## Step 1: Configure global blog defaults

Add a top-level `blog` block and a menubar link to `docmd.config.json`:

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Release notes, architecture deep dives, and migration guides.",
    "path": "/blog",
    "rss": true,
    "rssInFooter": true,
    "share": true,
    "articleList": true
  },
  "layout": {
    "menubar": {
      "enabled": true,
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "Blog", "url": "/blog/" }
      ]
    }
  }
}
```

## Step 2: Create the blog index page

Place `blog/index.md` using `layout: landing` and the self-closing `::: blogs` container:

```markdown "docs/blog/index.md"
---
title: "Blog"
description: "Engineering notes and product updates."
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

# Blog

::: blogs view:grid limit:8 cols:2 filter:true /:::
```

Readers get a responsive card grid (or switch `view:list` for a compact editorial archive), instant client-side tag filter chips, and automatic pagination.

## Step 3: Write your first article

Any Markdown file inside `blog/` (or anywhere with `layout: article`) gets a centred reading column, automatic reading-time estimate, left recent-posts rail, sticky share rail, and chronological Newer/Older post links:

```markdown "docs/blog/shipping-v1.md"
---
title: "Shipping v1.0"
description: "Highlights from our first stable release."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Engineering"
tags: ["Release", "Engineering"]
cover: "/assets/images/blog/v1-cover.webp"
---

Start writing in standard Markdown with full access to `::: code-group`, `::: diff`, and `::: changelog` containers.
```

## Automatic RSS 2.0 feed

Whenever your site includes at least one non-draft article, `docmd build` emits a valid RSS 2.0 + Atom self-link feed at `/blog/feed.xml`, injects `<link rel="alternate" type="application/rss+xml">` into `<head>`, and adds an **RSS** pill in the footer alongside `llms.txt`, `OKF`, and `Sitemap`.

## Further reading

- [Articles, Blog & RSS Guide](../layouts/article.md)
- [Blogs & Articles Container](../content/containers/blogs.md)
- [Menubar Configuration](../configuration/menubar.md)
