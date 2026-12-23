---
title: "Einen Technik-Blog und RSS-Feed direkt neben deinen Docs starten"
description: "Veröffentliche Engineering-Artikel, Release-Changelogs, Tag-Filter, Share-Leisten und einen automatischen RSS-2.0-Feed direkt in deinem bestehenden docmd-Projekt."
layout: article
date: "2026-12-05"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Blog", "Layouts"]
cover: "/assets/images/blog/docs-blog-and-rss.webp"
backLabel: "Zurück zum Blog"
---

Einen Engineering-Blog in einem separaten CMS zu pflegen erzeugt sofort Reibung: Autorinnen und Autoren müssen einen zweiten Editor lernen, Code-Snippets verlieren beim Syntax-Highlighting die Konsistenz und Lesende können Dokumentation und Ankündigungen nicht gemeinsam durchsuchen. In `docmd` v0.11 sind Blogs und RSS-2.0-Feeds direkt in den Core-Compiler integriert.

## Schritt 1: Globale Blog-Standards konfigurieren

Füge einen `blog`-Block auf oberster Ebene und einen Link in der Menüleiste in `docmd.config.json` hinzu:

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

## Schritt 2: Die Blog-Übersichtsseite erstellen

Lege `blog/index.md` mit `layout: landing` und dem selbstschließenden Container `::: blogs` an:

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

Lesende erhalten ein responsives Kartenraster (oder mit `view:list` ein kompaktes redaktionelles Archiv), sofortige clientseitige Tag-Filter-Chips und automatische Paginierung.

## Schritt 3: Deinen ersten Artikel schreiben

Jede Markdown-Datei innerhalb von `blog/` (oder an beliebiger Stelle mit `layout: article`) erhält eine zentrierte Lesespalte, eine automatische Schätzung der Lesezeit, eine linke Leiste mit aktuellen Beiträgen, eine fixierte Share-Leiste sowie chronologische Links zu neueren und älteren Beiträgen:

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

## Automatischer RSS-2.0-Feed

Sobald deine Site mindestens einen veröffentlichten Artikel (keinen Entwurf) enthält, erzeugt `docmd build` einen gültigen RSS-2.0-Feed mit Atom-Self-Link unter `/blog/feed.xml`, fügt `<link rel="alternate" type="application/rss+xml">` in `<head>` ein und ergänzt im Footer eine **RSS**-Pill neben `llms.txt`, `OKF` und `Sitemap`.

## Weiterführend

- [Leitfaden für Artikel, Blog & RSS](../layouts/article.md)
- [Container für Blogs & Artikel](../content/containers/blogs.md)
- [Menüleisten-Konfiguration](../configuration/menubar.md)
