---
title: "Landingpage-Layout"
description: "Erstelle Produkt-Startseiten und Showcase-Seiten in voller Breite, während Header, Suche, Theme-Umschalter und Footer erhalten bleiben."
type: guide
---

Verwende `layout: landing` (Aliase: `page`, `full`) für Produkt-Startseiten, Showcases und Blog-Übersichtsseiten in voller Breite. Sowohl die linke Sidebar als auch das rechte Inhaltsverzeichnis sind standardmäßig ausgeblendet, während Header, Menüleiste, Suche, Theme-Umschalter und Footer erhalten bleiben.

## Einfache Landingpage

Kombiniere `layout: landing` mit den Containern `::: hero`, `::: grids` und `::: tile`:

```markdown
---
title: "Willkommen in den Acme Docs"
description: "Dokumentation und SDK-Anleitungen für Acme."
layout: landing
---

::: hero layout:split glow:true
# Zuverlässige APIs entwickeln

Liefere typsichere Services ohne Boilerplate aus.

::: button "Schnellstart" url:"/getting-started/quick-start" icon:"rocket" /:::

== side
![Acme-Architektur](/assets/images/hero-preview.webp)
:::

::: grids
    ::: grid
        ::: tile "Schnellstart" url:"/getting-started/quick-start" icon:"rocket" description:"Erstelle deine erste Dokumentationsseite in unter einer Minute." /:::
    :::
    ::: grid
        ::: tile "API-Referenz" url:"/layouts/reference" icon:"terminal" description:"Erkunde REST-Endpunkte mit interaktiven Konsolen." /:::
    :::
    ::: grid
        ::: tile "Blog" url:"/blog/" icon:"newspaper" description:"Technische Deep Dives und Migrationsanleitungen." /:::
    :::
:::
```

## Standard-Elemente der Oberfläche

`layout: landing` behält Header, Menüleiste, Suchdialog, Theme-Umschalter und den vollbreiten Footer bei, blendet jedoch Breadcrumbs, Vor-/Zurück-Seitenlinks, Kopier-Widgets, Git-Aktionen im Footer und die schwebende KI-Eingabeleiste aus. Du kannst jedes dieser Elemente einzeln im Frontmatter überschreiben (`pageNavigation`, `copyWidgets`, `footerActions`, `sidebar`, `toc`).

## Wann Landingpage und wann Blank wählen?

- Wähle **`layout: landing`**, wenn du Markdown-Container in voller Breite nutzen möchtest, die Header, Navigation, Suche und Footer deines Templates übernehmen.
- Wähle **`layout: blank`**, wenn du eine komplett eigene HTML-/CSS-Marketingseite mit eigener Navigation oder `data-i18n`-Textersetzung baust.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Hero-Bereiche" url:"../content/containers/hero.md" icon:"sparkles" description:"Split- und Slider-Hero-Header direkt in Markdown bauen." /:::
    :::
    ::: grid
        ::: tile "Vorschau-Kacheln" url:"../content/containers/tile.md" icon:"layout-grid" description:"Verlinkte Showcase-Karten mit Icons und Titelbildern erstellen." /:::
    :::
    ::: grid
        ::: tile "Leer (No-Style)" url:"./blank.md" icon:"file-code" description:"Alle Template-Elemente für komplett eigene HTML-/CSS-Seiten entfernen." /:::
    :::
:::
