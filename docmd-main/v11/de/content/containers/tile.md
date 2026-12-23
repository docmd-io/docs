---
title: "Vorschau-Kacheln"
description: "Erstelle verlinkte Vorschau-Karten mit Icons, Titelbildern, Badges und ausgewogenen Rasterlayouts in docmd."
---

Der Container `tile` (Alias `preview-tile`) erstellt vollflächig anklickbare Navigationskarten mit einem Lucide-Icon-Badge oder einem 16:9-Titelbild, einem optionalen Status-Badge, einer Markdown-Beschreibung und einer unten ausgerichteten Aktionszeile. Alleinstehende Kacheln füllen die gesamte Breite aus und strecken sich innerhalb von `::: grids` automatisch auf einheitliche Höhe.

## Container-Syntax

### Icon-Kachel

```markdown
::: tile "Erste Schritte" url:"/getting-started/quick-start" icon:"rocket" badge:"Guide" cta:"Anleitung lesen"
Installiere docmd und kompiliere deine erste Website in unter 30 Sekunden.
:::
```

### Kachel mit Titelbild

```markdown
::: tile "Default-Template" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"v0.11"
Rahmenloses redaktionelles Layout mit Live-Farbpaletten und angedocktem KI-Assistenten.
:::
```

## Optionen & Attribute

| Attribut | Standard | Beschreibung |
| :--- | :--- | :--- |
| `title` | 1. Positionsargument | Fett dargestellte Überschrift der Kachel. |
| `url` / `href` / `link` | 2. Positionsargument | Ziel-URL. Weglassen für eine statische, nicht verlinkte Vorschaukarte. Externe `https://`-URLs öffnen sich mit einem externen Pfeil (`↗`) in einem neuen Tab. |
| `icon` | Kein Wert | Name eines Lucide-Icons, das in einem farblich getönten Akzent-Badge angezeigt wird. |
| `image` / `img` / `cover` | Kein Wert | URL eines Titelbilds für ein 16:9-Medienbanner am oberen Rand (`http(s):` oder relativ zum Root `/...`). |
| `badge` / `tag` | Kein Wert | Optionales Pill-Badge rechts oben im Kopfbereich der Kachel. |
| `cta` | `Explore` / `Open` | Eigene Beschriftung für den unteren Aktionslink neben dem Pfeil. |

## Live-Beispiele

### Gleich hohes Raster aus Icon-Kacheln

::: grids
::: grid
::: tile "Synchronisierte Code-Gruppen" url:"/content/containers/code-group" icon:"code-2" badge:"Neu"
Sprachunabhängige Code-Tabs, die sich die Auswahl der Lesenden seitenübergreifend merken.
:::
:::
::: grid
::: tile "OpenAPI-Referenz" url:"/plugins/openapi" icon:"terminal" badge:"Interaktiv" cta:"OpenAPI ansehen"
Breite zweispaltige Endpunkt-Dokumentation mit synchronisierten Codebeispielen und interaktiver Live- oder Mock-API-Konsole.
:::
:::
:::

### Titelbild-Kachel & Kachel mit externem Link

::: grids
::: grid
::: tile "Visuelle Dokumentationsvorschau" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"Template" cta:"Default ansehen"
Saubere redaktionelle Abstände, Live-Farbpalettenwechsel und Navigation ohne Konfiguration.
:::
:::
::: grid
::: tile "docmd auf GitHub" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"Open Source" cta:"Repository öffnen"
Entdecke den Quellcode des Monorepos, Release-Notes und Community-Plugins auf GitHub.
:::
:::
:::

### Alleinstehende Kacheln in voller Breite & statische Kacheln

::: tile "Dateibaum & Diff-Ansicht" url:"/content/containers/diff" icon:"git-compare" cta:"Diffs vergleichen"
Alleinstehende Kacheln füllen die Hauptlesespalte sauber aus, ganz ohne umschließendes Raster.
:::

::: tile "Statische Vorschau-Kachel (ohne Link)" icon:"layers" badge:"Info"
Lass `url` weg, wenn du eine hervorgehobene Feature-Karte ohne Navigationsfunktion möchtest.
:::
