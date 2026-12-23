---
title: "Markdown-Syntax"
description: "Standard-Bausteine von CommonMark und GitHub Flavored Markdown, die docmd nativ unterstützt, inklusive interaktiver Tabellen-Lightbox."
type: reference
---

`docmd` parst standardmäßiges CommonMark und GitHub Flavored Markdown (GFM) direkt ohne Zusatzkonfiguration. Jedes Formatierungselement kompiliert zu sauberem, semantischem HTML, das in allen Templates stimmig aussieht und zuverlässig in `llms.txt` extrahiert wird.

## Typografie-Grundlagen

| Stil | Syntax | Darstellung |
| :--- | :--- | :--- |
| Fett | `**fetter Text**` | **fetter Text** |
| Kursiv | `*kursiver Text*` | *kursiver Text* |
| Durchgestrichen | `~~gelöscht~~` | ~~gelöscht~~ |
| Inline-Code | `` `docmd build` `` | `docmd build` |
| Taste | `<kbd>⌘</kbd> + <kbd>K</kbd>` | <kbd>⌘</kbd> + <kbd>K</kbd> |

## Überschriftenhierarchie

Der Frontmatter-`title` rendert die `H1`-Überschrift der Seite. Beginne Dokumentabschnitte mit `##` (`H2`) und gliedere Unterabschnitte mit `###` (`H3`). Überschriften von `H2` bis `H4` füllen automatisch das Inhaltsverzeichnis auf der rechten Seite.

```markdown
## Hauptabschnitt

### Unterabschnitt

#### Ergänzendes Detail
```

Halte Überschriften schlicht und aussagekräftig ohne eingebettete Code-Snippets, damit das Inhaltsverzeichnis gut überflogen werden kann.

## Listen

Standardmäßige ungeordnete und geordnete Listen unterstützen Verschachtelung und eingebettete Codeblöcke:

```markdown
- Erster Punkt
  - Verschachteltes Detail
- Zweiter Punkt

1. `docmd build` ausführen
2. Mit `docmd doctor` prüfen
```

## Zitate

Stelle Zeilen ein `>` voran, um Zitate oder kurze redaktionelle Hinweise hervorzuheben:

> Dokumentation lässt sich am einfachsten pflegen, wenn sie direkt neben dem Code liegt, den sie beschreibt.

Für strukturierte Hinweise (`info`, `tip`, `warning`, `danger`) verwende den [Callouts-Container](../containers/callouts.md).

## Tabellen

GFM-Pipe-Tabellen unterstützen linksbündige (`:---`), zentrierte (`:---:`) und rechtsbündige (`---:`) Ausrichtung:

```markdown
| Engine | Runtime | Standard |
| :--- | :--- | :---: |
| `js` | Node.js-Bordmittel | Ja |
| `rust` | Natives NAPI-RS-Binary | Nein |
| `python` | Python-3.8+-Worker | Nein |
```

### Interaktive Tabellen-Lightbox

Breite Tabellen werden automatisch in einen horizontal scrollbaren Container verpackt und erhalten einen Erweiterungs-Button. Ein Klick darauf öffnet die Tabelle in einem vollflächigen Modal, sodass Lesende auch dichte Matrizen bequem ohne horizontales Gedränge prüfen können.

## Einbindung von rohem HTML

Standard-HTML-Blöcke werden standardmäßig direkt in Markdown gerendert (`security.html: "allow"`). Über die [Sicherheitskonfiguration](../../configuration/security.md) kannst du rohes HTML seitenweit einschränken oder entfernen.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Codeblöcke" url:"./code.md" icon:"code" description:"Syntax-Highlighting, Titel und Kopier-Buttons." /:::
    :::
    ::: grid
        ::: tile "Bilder" url:"./images.md" icon:"image" description:"Größen, Ausrichtung, Schatten, Galerien und Lightbox-Zoom." /:::
    :::
    ::: grid
        ::: tile "Verlinkung" url:"./linking.md" icon:"link" description:"URL-Normalisierung, Abschnittsanker sowie external:- und raw:-Präfixe." /:::
    :::
    ::: grid
        ::: tile "Erweiterte Formatierung" url:"./advanced.md" icon:"sparkles" description:"Aufgabenlisten, Element-Attribute, Fußnoten und Abkürzungen." /:::
    :::
:::
