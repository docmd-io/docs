---
title: "Artikel, Blog & RSS"
description: "Veröffentliche Engineering-Blogbeiträge und Ankündigungen direkt neben deiner Dokumentation mit layout: article, globaler Blog-Konfiguration und automatischen RSS-2.0-Feeds."
type: guide
---

Verwende `layout: article` (Aliase `blog`, `post`), um ausführliche Guides, Release-Ankündigungen und Engineering-Beiträge direkt in einer `docmd`-Website zu veröffentlichen. Standardmäßig blendet das Artikel-Layout die Dokumentations-Seitenleiste und das rechte Inhaltsverzeichnis aus, zentriert den Text in einer redaktionellen Lesespalte, zeigt links eine Liste aktueller Beiträge sowie eine fixierte Teilen-Leiste und generiert automatisch einen RSS-2.0-Feed.

## Artikelerkennung und Frontmatter

`docmd` registriert eine Seite als Blog-Artikel, sobald eine der beiden Bedingungen erfüllt ist:

- Das Frontmatter setzt `layout: article` (oder `blog` / `post`).
- Die Datei liegt innerhalb von `/blog/` oder `/articles/` (ausgenommen `index.md`).

Setze `draft: true` oder `listed: false`, um einen Beitrag aus Übersichten und Feeds auszublenden.

```yaml
---
title: "Offline-fähige mehrsprachige Vektorsuche ausliefern"
description: "Wie docmd über 200 Sprachen in 22 MB bis 93 MB ganz ohne externe Vektordatenbank indexiert."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Core Maintainer"
tags: ["Suche", "Engineering"]
cover: "/assets/images/blog/semantic-search.webp"
---
```

### Unterstütztes Artikel-Frontmatter

| Feld | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `layout` | `"article" \| "blog" \| "post"` | - | Aktiviert das redaktionelle Artikel-Layout und registriert den Beitrag. |
| `date` | `string` | `undefined` | ISO-Veröffentlichungsdatum (`YYYY-MM-DD`) für die Sortierung und RSS-`<pubDate>`. |
| `author` | `string \| object` | `undefined` | Autorenname oder `{ name, role?, avatar? }`. |
| `authorRole` / `authorAvatar` | `string` | `undefined` | Kurzform als Zeichenkette, wenn `author` ein einfacher Text ist. |
| `tags` | `string[] \| string` | `[]` | Themen-Chips im Kopfbereich und für interaktive `::: blogs`-Filter. |
| `cover` | `string` | `undefined` | URL des Hero-Titelbilds (Alias `image`), wird auch auf `::: blogs`-Karten angezeigt. |
| `excerpt` | `string` | Erster Absatz | Kurzbeschreibung für Übersichten und RSS-`<description>`. |
| `readingTime` | `number` | Automatisch berechnet | Explizite Lesezeit in Minuten. |
| `featured` | `boolean` | `false` | Markiert den Artikel für `::: blogs featured:true /:::`. |
| `draft` | `boolean` | `false` | Schließt den Artikel aus Übersichten und der RSS-Ausgabe aus. |
| `listed` | `boolean` | `true` | Lässt die Seite über ihre direkte URL erreichbar, ohne sie in Übersichten aufzuführen. |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | Passt den Zurück-Navigationslink an. |
| `articleList` | `boolean` | `blog.articleList` | Blendet die linke Liste aktueller Beiträge für diesen Artikel ein oder aus. |
| `share` | `boolean` | `blog.share` | Blendet die fixierte Teilen-Leiste für diesen Artikel ein oder aus. |

## Globale Blog-Konfiguration

Konfiguriere seitenweite Blog- und RSS-Standards unter `blog` auf oberster Ebene in `docmd.config.json`:

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Architektur-Notizen, Migrationen und Release-Einblicke.",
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

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Aktiviert die Artikelerkennung und die RSS-Feed-Generierung. |
| `title` | `string` | `"<title> Blog"` | RSS-Kanal-`<title>`. |
| `description` | `string` | `""` | RSS-Kanal-`<description>`. |
| `path` | `string` | `"/blog"` | Basis-URL-Pfad für die Blog-Übersicht und `feed.xml`. |
| `rss` | `boolean` | `true` | Erzeugt einen RSS-2.0-Feed samt Atom-Self-Link unter `<path>/feed.xml` (bis zu 50 neueste Beiträge) und `<link rel="alternate" type="application/rss+xml">` im `<head>`. |
| `rssInFooter` | `boolean` | `true` | Zeigt einen **RSS**-Link in den Ausgabe-Pills im Footer neben `llms.txt`, `OKF` und `Sitemap`. |
| `railLimit` | `number` | `12` | Maximale Anzahl an Beiträgen in der linken Artikelleiste. |
| `share` | `boolean` | `true` | Aktiviert die fixierte Teilen-Leiste (Link kopieren, X, LinkedIn, Reddit, Hacker News, E-Mail). |
| `articleList` | `boolean` | `true` | Zeigt die linke Liste aktueller Beiträge auf Desktop-Bildschirmen an. |
| `pageNavigation` | `boolean` | `true` | Zeigt am Ende des Artikels eine chronologische Navigation (**Neuerer Beitrag** / **Älterer Beitrag**). |

## Eine Blog-Übersichtsseite erstellen

Erstelle `blog/index.md` mit `layout: landing` in Kombination mit dem Container `::: blogs`:

```markdown
---
title: "Blog"
description: "Engineering-Guides und Produkt-Updates."
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Blogs- & Artikel-Container" url:"../content/containers/blogs.md" icon:"layout-grid" description:"Konfiguriere Raster- und Listenansichten, Paginierung, Tag-Filter und Sortierung." /:::
    :::
    ::: grid
        ::: tile "docmd-Blog" url:"../blog/index.md" icon:"newspaper" description:"Sieh dir Live-Beispiele mit layout: article und automatischem RSS an." /:::
    :::
:::
