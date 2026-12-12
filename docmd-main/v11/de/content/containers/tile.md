---
title: "Vorschaukacheln (Tile)"
description: "Erstellen Sie verlinkte Vorschaukarten mit Icons, Titelbildern, Badges und ausgewogenen Grids in docmd."
---

Der `tile`-Container (Alias `preview-tile`) erstellt vollständig klickbare Vorschaukarten mit Lucide-Icon oder 16:9-Titelbild, optionalem Badge, Beschreibung und ausgerichteter Aktionszeile. Einzeln füllen Kacheln die volle Breite, in `::: grids` gleichen sich ihre Höhen automatisch an.

## Container-Syntax

```markdown
::: tile "Schnellstart" url:"/getting-started/quick-start" icon:"rocket" badge:"Guide" cta:"Loslegen"
Installieren Sie docmd und erstellen Sie Ihre erste Seite in unter 30 Sekunden.
:::
```

## Unterstützte Attribute

| Attribut | Beschreibung |
| :--- | :--- |
| `title` | Kacheltitel (1. Positionsargument). |
| `url` / `href` / `link` | Ziel-URL (2. Positionsargument). Externe Links öffnen automatisch in einem neuen Tab. |
| `icon` | Optionales Lucide-Icon im Akzent-Badge. |
| `image` / `img` / `cover` | Optionales 16:9-Titelbild. |
| `badge` / `tag` | Optionales Status-Badge rechts oben. |
| `cta` | Eigener Linktext am unteren Rand (Standard: `Explore` bzw. `Open`). |

## Live-Beispiel

::: grids
::: grid
::: tile "Code-Gruppen" url:"/content/containers/code-group" icon:"code-2" badge:"Neu"
Sprachunabhängige Code-Tabs mit automatischer seitenübergreifender Synchronisation.
:::
:::
::: grid
::: tile "OpenAPI-Referenz" url:"/plugins/openapi" icon:"terminal" badge:"Interaktiv"
Zweispaltige Endpunkt-Dokumentation mit Code-Snippets sowie Live- und Mock-Try-It.
:::
:::
:::
