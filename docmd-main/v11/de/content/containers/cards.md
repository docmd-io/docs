---
title: "Karten (Cards)"
description: "Ordne Informationen in gerahmten, visuell abgegrenzten Containern für Feature-Raster und Landingpages in docmd."
---

Karten fassen zusammengehörige Inhalte in einem klaren, umrahmten Container mit optionaler Kopfzeile zusammen und schaffen eine übersichtliche visuelle Hierarchie auf deinen Dokumentationsseiten.

## Container-Syntax

```markdown
::: card [title:"Überschrift"] [icon:icon_name] # Öffnendes Card-Tag
Inhaltsblock mit Unterstützung für Markdown, Code-Snippets, Buttons und Callouts...
::: /card # Explizites schließendes Tag
```

## Funktionen & unterstützte Attribute

| Parameter / Eigenschaft | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Titel** | `"String"` \| `title:"..."` | Optionaler Kopfzeilentitel am oberen Rand der Karte (1. Positionsparameter oder `title:"..."`). |
| **Icon** | `icon:NAME` | Optional. Fügt ein [Lucide](external:https://lucide.dev/icons)-Icon neben dem Titeltext ein. |
| **Markdown-Inhalt** | Freitext | Unterstützt beliebige Markdown-Elemente, Codeblöcke, Listen, Buttons und verschachtelte Container. |


## Anwendungsbeispiele

### Feature-Highlight-Karte

Nutze eine Karte, um eine einzelne technische Funktion mit klarem Titel und Icon hervorzuheben:

```markdown
::: card title:"Asynchrone Generierung" icon:zap
Die Core-Engine arbeitet mit einer nicht-blockierenden I/O-Pipeline und kompiliert Tausende Seiten in Millisekunden.
::: /card
```

::: card "Asynchrone Generierung" icon:zap
Die Core-Engine arbeitet mit einer nicht-blockierenden I/O-Pipeline und kompiliert Tausende Seiten in Millisekunden.
:::

### Karte mit Aktions-Button

Karten verbinden Fließtext, Inline-Code, Listen und Aktions-Buttons zu einem eigenständigen Call-to-Action-Block:

```markdown
::: card title:"Lokalisierung" icon:languages
Kompiliere übersetzte Dokumentationsbäume aus einer einzigen `docmd.config.json` mit automatischem Sprachwechsel und sprachbewusster Suche.

::: button "Leitfaden zur Lokalisierung" ../../configuration/localisation/index.md /:::
::: /card
```

::: card title:"Lokalisierung" icon:languages
Kompiliere übersetzte Dokumentationsbäume aus einer einzigen `docmd.config.json` mit automatischem Sprachwechsel und sprachbewusster Suche.

::: button "Leitfaden zur Lokalisierung" ../../configuration/localisation/index.md /:::
::: /card

### Mehrspaltiges Layout

Umschließe mehrere Karten mit einem `grids`-Container für ein responsives mehrspaltiges Layout:

```markdown
::: grids
    ::: grid
        ::: card title:"Primärer Knoten"
        Konfigurationsoptionen für Master-Instanzen.
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Sekundärer Knoten"
        Konfigurationsoptionen für Replikat-Instanzen.
        ::: /card
    ::: /grid
::: /grids
```

::: grids
    ::: grid
        ::: card "Primärer Knoten"
        Konfigurationsoptionen für Master-Instanzen.
        ::: /card
    ::: /grid
    ::: grid
        ::: card "Sekundärer Knoten"
        Konfigurationsoptionen für Replikat-Instanzen.
        ::: /card
    ::: /grid
::: /grids
