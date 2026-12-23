---
title: "Frontmatter-Referenz"
description: "Konfiguriere seitenbezogene Metadaten, Layouts, Blog-Felder, Indexierung und SEO-Überschreibungen über YAML-Frontmatter."
type: reference
---

Lege seitenbezogene Überschreibungen per YAML-Frontmatter zwischen drei Bindestrichen (`---`) am Anfang jeder Markdown- oder MDX-Datei fest. Jeder Schlüssel ist optional; fehlt das Frontmatter, greift `docmd` auf deine globale `docmd.config.json` und die erste `H1`-Überschrift der Seite zurück.

## Kern-Metadaten

| Schlüssel | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | `string` | Erste `H1` | Setzt HTML-`<title>`, Breadcrumbs, Sucheintrag und Seitenüberschrift. |
| `description` | `string` | `seo.defaultDescription` | Meta-Beschreibung für Suchmaschinen, Social Cards, `llms.txt` und OKF-Manifeste. |
| `keywords` | `string[] \| string` | `[]` | Wird in `<meta name="keywords">` eingefügt und als OKF-Konzept-Tags extrahiert. |
| `tags` | `string[] \| string` | `[]` | Tags für OKF-Wissensgraphen und interaktive `::: blogs`-Filter. |
| `type` | `string` | `"concept"` | Explizite OKF-Konzeptklassifikation (zum Beispiel `guide`, `reference`, `plugin`, `api`). |

::: callout tip "Metadaten für Suche und KI" icon:sparkles
Setze auf jeder Seite explizite Werte für `title` und `description`. Sowohl die clientseitige Suche als auch `llms.txt`- und OKF-Manifeste nutzen sie für präzises Ranking und klare Zusammenfassungen.
:::

## Layout- und Ansichtssteuerung

| Schlüssel | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `layout` | `string` | `"doc"` | Seiten-Shell: `"doc"`, `"article"` (Aliase `"blog"`, `"post"`), `"landing"` (Aliase `"page"`, `"full"`), `"reference"` (Aliase `"api"`, `"api-reference"`) oder `"blank"` (Aliase `"raw"`, `"none"`, `"no-style"`). |
| `template` | `string` | Globales `template` | Überschreibt das aktive Template (`default`, `classic`, `summer` oder eigenes Paket) für diese Seite. |
| `sidebar` | `boolean` | Layout-Standard | Blendet die linke Navigationsleiste explizit ein oder aus. |
| `toc` | `boolean \| "hidden"` | Layout-Standard | Blendet das rechte Inhaltsverzeichnis ein oder aus. |
| `pageNavigation` | `boolean` | Globales `pageNavigation` | Blendet die Links zur vorherigen/nächsten Seite ein oder aus (Alias `prevNext`). |
| `copyWidgets` | `boolean` | Globales `copyWidgets` | Blendet die Aktionsleiste für „Markdown kopieren / KI fragen“ ein oder aus (Alias `pageActions`). |
| `footerActions` | `boolean` | `true` | Blendet Git-Verlauf und „Diese Seite bearbeiten“ ein oder aus (Alias `git`). |
| `hideTitle` | `boolean` | `false` | Unterdrückt die automatische Ausgabe des `H1`-Titels aus dem Frontmatter. |
| `titleSeparator` | `string` | Globales `titleSeparator` | Eigenes Trennzeichen zwischen Seitentitel und Website-Titel (zum Beispiel `"-"`, `"\|"`). |
| `titleAppend` | `boolean` | `true` | Setze `false`, um den globalen Website-Titel aus `<title>` und Social Cards wegzulassen. |
| `headingIds` | `"nested" \| "github"` | `"nested"` | Überschreibt `markdown.headingIds` für die Erzeugung von Anker-IDs auf dieser Seite. |
| `bodyClass` | `string` | `""` | Hängt eigene CSS-Klassen an das `<body>`-Element an. |
| `noStyle` | `boolean` | `false` | Älterer Alias für `layout: blank`. Kombiniere ihn mit `components:`, um einzelne Shell-Bestandteile gezielt wieder zu aktivieren. |

## Artikel- und Blog-Felder

Wird bei `layout: article` genutzt (oder für jede Markdown-Datei unter `/blog/` oder `/articles/`):

| Schlüssel | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `date` | `string` | `undefined` | ISO-Veröffentlichungsdatum (`"2026-12-23"`) für chronologische Sortierung und RSS-`<pubDate>`. |
| `author` | `string \| object` | `undefined` | Name des Autors oder `{ name, role, avatar }`. |
| `authorRole` | `string` | `undefined` | Kurzform für die Rolle, wenn `author` ein einfacher Text ist. |
| `authorAvatar` | `string` | `undefined` | Kurzform für die Avatar-URL, wenn `author` ein einfacher Text ist. |
| `cover` | `string` | `undefined` | URL des Hero-Titelbilds (Alias `image`), wird auch auf `::: blogs`-Karten angezeigt. |
| `excerpt` | `string` | Erster Absatz | Eigene Kurzfassung für `::: blogs`-Übersichten und RSS-Feeds. |
| `readingTime` | `number` | Automatisch berechnet | Explizite Lesezeit in Minuten. |
| `featured` | `boolean` | `false` | Markiert den Beitrag für `::: blogs featured:true /:::`. |
| `draft` | `boolean` | `false` | Schließt den Beitrag aus `::: blogs`-Listen und RSS-Feeds aus. |
| `listed` | `boolean` | `true` | Setze `false`, damit die URL erreichbar bleibt, aber nicht in Übersichten erscheint. |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | Passt den Zurück-Link im Artikelkopf und in der Seitenleiste an. |
| `articleList` | `boolean` | `blog.articleList` | Blendet die linke Liste aktueller Beiträge ein oder aus. |
| `share` | `boolean` | `blog.share` | Blendet die fixierte Leiste zum Teilen in sozialen Netzwerken ein oder aus. |

## Indexierung, SEO und Plugin-Überschreibungen

| Schlüssel | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `noindex` | `boolean` | `false` | Schließt die Seite von Suchindex, `sitemap.xml`, `llms.txt` und OKF-Bundles aus. |
| `llms` | `boolean` | `true` | Setze `false`, um die Seite ausschließlich aus `llms.txt` und `llms-full.txt` auszuschließen. |
| `okf` | `boolean` | `true` | Setze `false`, um die Seite ausschließlich aus `/okf/`-Bundles auszuschließen. |
| `aiBots` | `boolean` | `seo.aiBots` | Setze `false`, um `noindex`-Direktiven für KI-Crawler auszugeben. |
| `image` | `string` | `seo.openGraph.defaultImage` | Vorschaubild-URL für OpenGraph und Twitter. |
| `canonicalUrl` | `string \| false` | Automatisch generiert | Eigene kanonische URL oder `false`, um das Canonical-Tag zu unterdrücken. |
| `ldJson` | `object \| array` | `undefined` | Benutzerdefiniertes Schema.org-JSON-LD im `<head>`. |
| `seo` | `object` | `{}` | Seitenbezogene Überschreibungen für `@docmd/plugin-seo`. |

## Komponenten gezielt auf Blank-Seiten aktivieren

Wenn du `layout: blank` (oder `noStyle: true`) verwendest, kannst du einzelne Shell-Komponenten über `components` wieder hinzuschalten:

```yaml
---
title: "Eigene Landingpage"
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

Sieh dir [Leere Seiten (Blank / No-Style)](../layouts/blank.md) an, um die vollständige Komponenten-Matrix und den `data-i18n`-Ersetzungsmodus kennenzulernen.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Layouts-Übersicht" url:"../layouts/index.md" icon:"layout-template" description:"Entdecke die Layouts doc, article, landing, API-Referenz und blank." /:::
    :::
    ::: grid
        ::: tile "Artikel & Blog" url:"../layouts/article.md" icon:"newspaper" description:"Konfiguriere globale Blog-Standards, RSS-2.0-Feeds und Artikel-Metadaten." /:::
    :::
    ::: grid
        ::: tile "SEO-Plugin" url:"../plugins/seo.md" icon:"search-check" description:"Konfiguriere seitenweite OpenGraph-Karten, JSON-LD und Regeln für KI-Bots." /:::
    :::
:::
