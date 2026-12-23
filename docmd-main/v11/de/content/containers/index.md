---
title: "Container"
description: "Vollständige Übersicht aller integrierten und per Plugin bereitgestellten Markdown-Container in docmd, inklusive Syntaxregeln, kanonischem /:::-Abschluss und Verschachtelung."
type: reference
---

`docmd` erweitert Standard-Markdown um strukturierte Container für Callouts, Raster, synchronisierte Code-Gruppen, Diffs, Dateibäume, API-Parameter, Farbpaletten, interaktive Playgrounds und Inline-Icons. Jeder Container wird ohne Boilerplate in semantisches HTML kompiliert.

![Illustration modularer Markdown-Container-Blöcke](/assets/images/docs/containers-blocks.webp){.size-large .align-centre}

::: callout tip "Aliase aus VitePress und Docusaurus werden unterstützt" icon:sparkles
Gängige Hinweis-Aliase (`::: info`, `::: note`, `::: tip`, `::: warning`, `::: caution`, `::: danger`, `::: details`) sowie die Schreibweise ohne Leerzeichen (`:::tabs`) funktionieren sofort, ohne dass bestehendes Markdown umgeschrieben werden muss.
:::

## Einheitliche Block- und Inline-Syntax

Block-Container beginnen mit `::: <name>` und enden mit `:::` oder explizit mit `::: /<name>`. Einzeilige, selbstschließende Container (`button`, `tag`, `icon`, `embed`, `blogs` sowie einzeilige Varianten von `color`, `tile`, `diff`, `playground` und `openapi`) enden mit dem kanonischen `/:::`:

```markdown
::: card "Architekturübersicht" icon:"cpu" # Block-Container
Unterstützt **Markdown**, Codeblöcke und verschachtelte Container.
::: /card

::: button "Schnellstart" url:"/getting-started/quick-start" icon:"rocket" /:::
::: icon check color:success /:::
```

## Verfügbare Container

| Container | Schlüsselwort | Selbstschließend | Zweck |
| :--- | :--- | :---: | :--- |
| **[Callouts](callouts.md)** | `callout` | Nein | Semantische Hinweise (`info`, `tip`, `warning`, `danger`) |
| **[Karten](cards.md)** | `card` | Nein | Eingerahmte Inhaltsboxen für Highlights und Raster |
| **[Raster](grids.md)** | `grids`, `grid` | Nein | Automatisch angepasste mehrspaltige Layouts |
| **[Vorschau-Kacheln](tile.md)** | `tile` | Optional | Verlinkte Showcase-Karten mit Icons oder Titelbildern |
| **[Blogs & Artikel](blogs.md)** | `blogs`, `articles` | Ja | Filterbare, paginierte Artikelraster und -listen |
| **[Tabs](tabs.md)** | `tabs`, `tab` | Nein | Umschaltbare Inhaltsbereiche mit seitenübergreifender Synchronisation |
| **[Code-Gruppen](code-group.md)** | `code-group` | Nein | Synchronisierte Code-Tabs für mehrere Sprachen und Paketmanager |
| **[Diff-Ansicht](diff.md)** | `diff` | Dateimodus | Einheitliche und geteilte Diffs aus Inline-Code oder Projektdateien |
| **[Dateibaum](filetree.md)** | `filetree` | Nein | Visuelle Verzeichnisbäume mit Hervorhebungen und Kommentaren |
| **[Parameter & Felder](param.md)** | `param`, `field` | Nein | API-, CLI- und Konfigurationsparameter mit Typ-Pills |
| **[Farbblöcke](colors.md)** | `colors`, `color` | Einzeilig | Palettenkarten mit automatischem WCAG-Kontrast und Klick-zum-Kopieren-Pills |
| **[Schritte](steps.md)** | `steps`, `step` | Nein | Nummerierte Ablauf-Timelines mit Anker-Permalinks |
| **[Klappbare Abschnitte & Akkordeons](collapsible.md)** | `collapsible`, `accordion-group` | Nein | Aufklappbare Bereiche und exklusive Akkordeon-Gruppen |
| **[Playground](playground.md)** | `playground` | Dateimodus | Interaktive Sandbox für JS, HTML und CSS |
| **[Mermaid-Diagramme](mermaid.md)** | `mermaid` | Nein | Fluss- und Sequenzdiagramme mit Zoom-Steuerung |
| **[Hero-Bereiche](hero.md)** | `hero`, `slide` | Nein | Geteilte Landingpage-Header und Scroll-Snap-Slider |
| **[Changelogs](changelogs.md)** | `changelog`, `log` | Nein | Zeitlich gegliederte Release-Verläufe |
| **[Buttons](buttons.md)** | `button` | Ja | Auffällige interne oder externe Navigationslinks |
| **[Tags](tags.md)** | `tag` | Ja | Farbige Versions-, Status- oder verlinkte Badges |
| **[Icons](icons.md)** | `icon` | Ja | Inline- und freistehende SVG-Icons aus Lucide oder Iconify |
| **[Tooltips](tooltip.md)** | `tip`, `tooltip` | Inline | Begriffserklärungen beim Hovern und Block-Wrapper |
| **[URL-Einbettungen](embed.md)** | `embed` | Ja | Verzögerungsfreie Video- und Medieneinbettungen über `embed-lite` |
| **[OpenAPI](../../plugins/openapi.md)** | `openapi` | Dateimodus | Interaktive OpenAPI-3.x-Referenz mit Try-It-Konsole |
| **[Threads](../../plugins/threads.md)** | `threads` | Nein | Inline-Review-Diskussionen auf dem Live-Server (`docmd serve`) |

## Regeln für das Parsen von Attributen

Container-Kopfzeilen akzeptieren positionale Strings in Anführungszeichen, benannte `key:value`- oder `key="value"`-Attribute sowie abschließende `# comments`:

- **Positionale Kurzform**: Zeichenketten in Anführungszeichen werden automatisch dem Hauptfeld zugeordnet (etwa `title` oder `url`).
- **Benannte Angaben**: `title:"..."`, `url:"..."`, `icon:"..."`, `color:#...` können in beliebiger Reihenfolge stehen.
- **Inline-Kommentare**: Text nach `#` in der öffnenden oder schließenden Marker-Zeile wird vor dem Rendern entfernt.

## Verschachtelung und explizite Abschlüsse

Wenn du Container ineinander verschachtelst, verwende explizit benannte schließende Tags (`::: /callout`, `::: /card`), damit jede Blockgrenze eindeutig bleibt:

```markdown
::: card "Asynchrone Build-Pipeline" icon:"cpu"
    ::: callout info "Inkrementeller Cache"
    Unveränderte Seiten überspringen die Neukompilierung über `.docmd/`.
    ::: /callout
    ::: button "Engines entdecken" url:"../../engines/index.md" icon:"arrow-right" /:::
::: /card
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Verschachtelte Container" url:"./nested-containers.md" icon:"layers" description:"Kompositionsmuster und Empfehlungen für Verschachtelungen." /:::
    :::
    ::: grid
        ::: tile "MDX-Komponenten" url:"../mdx.md" icon:"component" description:"Nutze JSX-Syntax für dieselben zugrundeliegenden Container-Bausteine." /:::
    :::
:::
