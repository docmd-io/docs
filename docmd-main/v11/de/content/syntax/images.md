---
title: "Bilder & visuelle Medien"
description: "Bette Bilder mit integrierten Größen-, Ausrichtungs- und Schattenklassen, HTML5-Figure-Bildunterschriften, responsiven Galerien und Lightbox-Zoom ein."
type: reference
---

Nutze die Standard-Markdown-Bildsyntax, um visuelle Medien einzubinden. Lege Bilder in `assets/images/` (oder `public/`) ab, damit Pfade über Versionen und Workspaces hinweg konsistent bleiben.

```markdown
![Architekturdiagramm](/assets/images/architecture.png "Optionaler Tooltip-Titel")
```

![Illustration eines Multi-Projekt-Workspaces](/assets/images/blog/multi-repo-workspaces.webp){.size-medium .align-centre}

Im Default-Template werden Markdown-Bilder rahmenlos mit einem dezenten Schatten (`--image-shadow`) und abgerundeten Ecken (`--image-border-radius: 12px`) dargestellt.

## Größenklassen

Hänge direkt nach dem Bild Attributklassen in `{ }` an, um die maximale Breite zu steuern:

| Klasse | Maximale Breite | Typische Verwendung |
| :--- | :--- | :--- |
| `.size-small` | `300px` | Logos, Badges, schmale Mobile-Screenshots |
| `.size-medium` | `500px` | Terminal-Ausgaben und fokussierte UI-Bereiche |
| `.size-large` | `800px` | Breite Architekturdiagramme |

```markdown
![Kleine Icon-Vorschau](/assets/icon.png){.size-small}
![Terminal-Aufnahme](/assets/terminal.webp){.size-medium}
![Architekturübersicht](/assets/diagram.webp){.size-large}
```

## Ausrichtungs- und Rahmenklassen

Kombiniere Ausrichtungs- und Rahmenklassen im selben Attributblock:

| Klasse | Wirkung |
| :--- | :--- |
| `.align-centre` / `.align-center` | Zentriert das Bild horizontal als Blockelement |
| `.align-left` / `.float-left` | Lässt das Bild links schweben, sodass Text daneben umfließt |
| `.align-right` / `.float-right` | Lässt das Bild rechts schweben, sodass Text daneben umfließt |
| `.no-shadow` | Entfernt den standardmäßigen `--image-shadow`-Schatten (nützlich für transparente Logos oder flache Illustrationen) |
| `.with-border` | Fügt einen feinen 1px-Rahmen mit `--image-border-color` hinzu |
| `.with-shadow` | Wendet den Schatten explizit in den Templates Classic und Summer an |

```markdown
![Zentriertes transparentes Diagramm](/assets/diagram.svg){.align-centre .no-shadow}
![Eingerahmter Screenshot](/assets/dashboard.webp){.size-large .with-border}
```

## Benutzerdefinierte CSS-Variablen

Überschreibe Bild-Tokens für die Templates Default, Classic und Summer in deinem eigenen Stylesheet:

| Variable | Zweck |
| :--- | :--- |
| `--image-shadow` | Standardschatten für Bilder im Inhalt |
| `--image-border-radius` | Eckenradius (Standard `12px` im Default-Template) |
| `--image-border-color` | Rahmenfarbe für `.with-border` |
| `--image-caption-text` | Textfarbe für `<figcaption>`-Bildunterschriften |
| `--lightbox-bg` / `--lightbox-text` | Hintergrund- und Beschriftungsfarben im Zoom-Modal |

## HTML5-Bildunterschriften (`figure`)

Verwende `<figure>` und `<figcaption>`, wenn ein Bild eine sichtbare Bildunterschrift erhalten soll:

```html
<figure>
  <img src="/assets/diagram.png" alt="Multi-Region-Deployment-Topologie">
  <figcaption>Abbildung 1: Statische Multi-Region-CDN-Topologie.</figcaption>
</figure>
```

## Responsive Bildergalerien

Umschließe mehrere `<figure>`-Elemente mit `<div class="image-gallery">`, um ein responsives Raster zu erzeugen. Bilder innerhalb von `.image-gallery` erhalten automatisch Lightbox-Zoom:

```html
<div class="image-gallery">
  <figure>
    <img src="/assets/analytics.webp" alt="Analytics-Dashboard">
    <figcaption>Einheitliche Projekt-Analytics</figcaption>
  </figure>
  <figure>
    <img src="/assets/settings.webp" alt="Workspace-Einstellungen">
    <figcaption>BYOK-Provider-Konfiguration</figcaption>
  </figure>
</div>
```

## Lightbox-Zoom-Overlays

Füge `.lightbox` an ein beliebiges Markdown-Bild an, um eine Vergrößerung per Klick im Modal zu aktivieren. Das Lightbox-Skript wird nur auf Seiten geladen, die tatsächlich `.lightbox` oder `.image-gallery` verwenden.

```markdown
![Schematische Systemarchitektur](/assets/schematic.webp){.lightbox}
```

Ein Klick auf ein Lightbox-Bild öffnet es zentriert in einem hochauflösenden Modal auf Basis der [Browser- & Events-API](../../api/browser.md). Mit `Escape`, einem Klick auf den Hintergrund oder dem Schließen-Button lässt es sich wieder schließen.

::: callout tip "Alt-Texte für Barrierefreiheit und KI" icon:sparkles
Schreibe für jedes Bild einen aussagekräftigen `alt`-Text. Screenreader lesen ihn vor, und `llms.txt` übernimmt ihn, damit KI-Agenten verstehen, was Screenshots und Diagramme zeigen.
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Asset-Verwaltung" url:"../../theming/assets-management.md" icon:"folder" description:"Organisiere Bilder in assets/, public/ und gemeinsamen Workspace-Verzeichnissen." /:::
    :::
    ::: grid
        ::: tile "Schriftarten & Branding" url:"../../theming/fonts-branding.md" icon:"palette" description:"Überschreibe CSS-Variablen für Bilder, Farben und Typografie." /:::
    :::
:::
