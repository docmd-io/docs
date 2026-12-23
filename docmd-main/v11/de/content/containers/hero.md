---
title: "Hero-Bereiche"
description: "Erstelle Landingpage-Header mit geteilten Medienbereichen, sanftem Leuchteffekt und Scroll-Snap-Slidern direkt in Markdown."
type: container
---

Der Container `hero` erzeugt vollflächige Landingpage-Header mit geteiltem Text- und Medienlayout, radialem Hintergrundleuchten und mehrseitigen Karussells, ganz ohne eigene HTML-Layouts schreiben zu müssen.

## Live-Vorschau

::: hero layout:split glow:true
<p style="font-size:2rem;font-weight:750;line-height:1.15;margin:0 0 0.5rem;">docmd</p>

Isomorpher Markdown-Compiler. Dokumentation für Menschen und KI-Agenten.

::: button "Schnellstart" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero

## Syntax

```markdown
::: hero layout:slider glow:true
::: slide
# Schnelle statische Builds
Kompiliere Markdown in einem einzigen Befehl zu statischem HTML, Offline-Suche und KI-Ausgaben.
::: /slide

::: slide
# KI-bereites Wissen
Erzeuge automatisch llms.txt, OKF-Konzeptgraphen und einen lokalen MCP-Server.
::: /slide
::: /hero
```

## Optionen und Attribute

| Attribut | Werte | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `layout` | `split` \| `slider` | Standardmäßig zentriert | `split` trennt Text und Medien über `== side`; `slider` erstellt ein Scroll-Snap-Karussell. |
| `glow` | `true` \| `false` | `false` | Fügt ein dezentes radiales Akzentleuchten hinter dem Hero-Container hinzu. |
| `::: slide` | Untercontainer | - | Umschließt jede einzelne Karussell-Folie innerhalb von `layout:slider` (das ältere `== slide` wird ebenfalls unterstützt). |
| `== side` | Trenner | - | Trennt den Haupttext (links) von den Medien (rechts) innerhalb von `layout:split`. |

## Beispiele

### Geteiltes Header-Layout

```markdown
::: hero layout:split glow:true
# docmd
Dokumentation für Menschen und KI-Agenten.

::: button "Schnellstart" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero
```

### Mehrseitiges Karussell

::: hero layout:slider
::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">Isomorphe Core-Engine</p>

Kompiliert statisch zur Build-Zeit und läuft direkt im Browser für sofortige Live-Vorschauen.
::: /slide

::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">KI-Kontextgenerierung</p>

Erstellt bei jedem Build automatisch strukturierte `llms.txt`-Dateien und Open-Knowledge-Format-Bundles.
::: /slide
::: /hero

::: callout tip "Stapelreihenfolge auf Mobilgeräten" icon:lightbulb
Platziere primäre Handlungsaufforderungen (`::: button`) vor `== side`, damit Text und Buttons auf schmalen Bildschirmen oberhalb von Bildern oder Videos erscheinen.
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Landingpage-Layout" url:"../../layouts/landing.md" icon:"layout-dashboard" description:"Kombiniere Hero-Bereiche mit Landingpages in voller Breite." /:::
    :::
    ::: grid
        ::: tile "Vorschau-Kacheln" url:"./tile.md" icon:"layout-grid" description:"Lasse auf einen Hero-Header anklickbare Feature-Kacheln folgen." /:::
    :::
:::
