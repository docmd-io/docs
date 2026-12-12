---
title: "Vorschaukacheln"
description: "Erstellen Sie verlinkte Vorschaukarten mit Icons, Coverbildern, Badges und gleichmäßigen Rasterlayouts in docmd."
---

Der `tile`-Container (Alias `preview-tile`) erzeugt vollflächig klickbare Navigationskarten mit Lucide-Icon-Badge oder 16:9-Coverbild, optionalem Status-Badge, Markdown-Beschreibung und sauber ausgerichteter Fußzeile.

## Unterstützte Attribute

| Attribut | Standard | Beschreibung |
| :--- | :--- | :--- |
| `title` | 1. Position | Titel der Kachel. |
| `url` / `href` / `link` | 2. Position | Ziel-URL (ohne URL statische Karte; externe Links öffnen im neuen Tab mit `↗`). |
| `icon` | Keine | Lucide-Icon im akzentfarbenen Badge. |
| `image` / `img` / `cover` | Keine | Coverbild im 16:9-Kopfbereich. |
| `badge` / `tag` | Keine | Optionales Status-Pill rechts oben. |
| `cta` | `Explore` / `Open` | Benutzerdefiniertes Link-Label in der Fußzeile. |

## Live-Beispiele

### Gleichhohes Icon-Raster

::: grids
::: grid
::: tile "Code-Gruppen" url:"/de/content/containers/code-group" icon:"code-2" badge:"Neu"
Sprachunabhängige, synchronisierte Code-Tabs über mehrere Seiten hinweg.
:::
:::
::: grid
::: tile "OpenAPI-Referenz" url:"/de/plugins/openapi" icon:"terminal" badge:"Interaktiv" cta:"OpenAPI ansehen"
Zweispaltige Endpunkt-Dokumentation mit Code-Beispielen und interaktiver API-Konsole.
:::
:::
:::

### Coverbild-Banner & Externer Link

::: grids
::: grid
::: tile "Visuelle Dokumentationsvorschau" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"Template" cta:"Vorschau öffnen"
Rahmenloses Editorial-Layout mit Live-Paletten und integriertem KI-Assistenten.
:::
:::
::: grid
::: tile "docmd auf GitHub" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"Open Source" cta:"Repository öffnen"
Quellcode, Release-Notes und Community-Plugins im Monorepo ansehen.
:::
:::
:::

### Einzelne Vollbreiten- & Statische Kachel

::: tile "Dateibaum & Diff-Viewer" url:"/de/content/containers/diff" icon:"git-compare" cta:"Diffs vergleichen"
Alleinstehende Kacheln füllen die Hauptspalte ohne zusätzliches Grid-Wrapper-Element aus.
:::

::: tile "Statische Kachel (ohne Link)" icon:"layers" badge:"Info"
Ohne `url`-Attribut entsteht eine ruhige hervorgehobene Informationskarte.
:::
