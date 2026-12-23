---
title: "Seiten-Layouts"
description: "Wechsle jede Markdown-Seite per Frontmatter zwischen doc, article, landing, API-Referenz und blank in allen docmd-Templates."
type: concept
---

Jedes `docmd`-Template (`default`, `classic` und `summer`) unterstützt fünf integrierte Seiten-Layouts, die du im YAML-Frontmatter über `layout` steuerst. So kannst du Dokumentationsseiten, redaktionelle Blog-Artikel, breite API-Referenzen, Marketing-Landingpages und eigene HTML-Seiten in einem einzigen Projekt kombinieren.

![Illustration zum modularen Seiten-Layout-System](/assets/images/docs/layouts-system.webp){.size-large .align-centre}

## Integrierte Layouts

| Layout | Aliase | Sidebar | Rechtes Inhaltsverzeichnis | Ideal für |
| :--- | :--- | :---: | :---: | :--- |
| `doc` *(Standard)* | - | Sichtbar | Sichtbar | Klassische technische Anleitungen und Referenzen |
| `reference` | `api`, `api-reference` | Sichtbar | Ausgeblendet | Breite OpenAPI-Konsolen, SDK-Referenzen, umfangreiche Parametertabellen |
| `article` | `blog`, `post` | Ausgeblendet (Leiste mit aktuellen Beiträgen) | Ausgeblendet (Teilen-Leiste) | Blog-Artikel, Changelogs, ausführliche Technik-Beiträge |
| `landing` | `page`, `full` | Ausgeblendet | Ausgeblendet | Produkt-Startseiten, Blog-Übersichten, Showcase-Grids |
| `blank` | `raw`, `none`, `no-style`, `noStyle: true` | Ausgeblendet | Ausgeblendet | Eigene HTML-/CSS-Seiten ohne Standard-Oberfläche mit optionalem `components:`-Opt-in |

## Explizite Überschreibungen pro Seite

Jedes Layout bringt sinnvolle Standardwerte für die Oberflächenelemente mit, die du im Frontmatter einzeln überschreiben kannst:

```yaml
---
title: "Eigener Leitfaden"
layout: article
sidebar: true
toc: true
share: false
pageNavigation: false
---
```

Unterstützte Überschreibungen für Oberflächenelemente: `sidebar`, `toc`, `pageNavigation` (`prevNext`), `copyWidgets` (`pageActions`), `footerActions` (`git`), `articleList` und `share`.

## Layouts entdecken

::: grids
    ::: grid
        ::: tile "API-Referenz-Layout" url:"./reference.md" icon:"terminal" badge:"GET" description:"Breites Zweispalt-Layout mit automatischer OpenAPI-Erkennung und HTTP-Methoden-Badges in der Navigation." /:::
    :::
    ::: grid
        ::: tile "Artikel & Blog" url:"./article.md" icon:"newspaper" description:"Redaktionelle Lesespalte, globale Blog-Konfiguration, RSS-2.0-Feeds und Artikel-Metadaten." /:::
    :::
    ::: grid
        ::: tile "Landingpages" url:"./landing.md" icon:"layout-dashboard" description:"Marketing- und Showcase-Seiten in voller Breite mit Header und Footer der Website." /:::
    :::
    ::: grid
        ::: tile "Leer (No-Style)" url:"./blank.md" icon:"file-code" description:"HTML-Leinwand ohne Standard-Oberfläche mit selektivem Komponenten-Opt-in und data-i18n-String-Modus." /:::
    :::
:::
