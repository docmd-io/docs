---
title: "Erweiterte Markdown-Syntax"
description: "Nutze Aufgabenlisten, Emoji-Shortcodes, eigene Element-Attribute, Fußnoten, Definitionslisten und globale Abkürzungen in docmd."
type: reference
---

Über CommonMark und Tabellen hinaus aktiviert `docmd` Erweiterungen von GitHub Flavored Markdown sowie sichere Attributblöcke für Elemente, damit du technische Texte gezielt aufwerten kannst, ohne auf rohes HTML ausweichen zu müssen.

## Aufgabenlisten

Halte Checklisten und Migrationsschritte mit `[ ]` und `[x]` fest:

```markdown
- [x] `docmd build` ausführen
- [x] Ausgabe mit `docmd doctor` prüfen
- [ ] Statisches Verzeichnis `site/` veröffentlichen
```

- [x] `docmd build` ausführen
- [x] Ausgabe mit `docmd doctor` prüfen
- [ ] Statisches Verzeichnis `site/` veröffentlichen

## Inline-Emoji-Shortcodes

Standard-Emoji-Shortcodes werden direkt im Fließtext gerendert:

```markdown
Schnelle Dokumentation ausliefern :rocket: ohne unnötigen Laufzeit-Ballast :sparkles:
```

Schnelle Dokumentation ausliefern :rocket: ohne unnötigen Laufzeit-Ballast :sparkles:

Für scharfe UI-Icons, die Textfarbe und -größe übernehmen, empfiehlt sich der [Icons-Container](../containers/icons.md).

## Benutzerdefinierte Element-Attribute

Ergänze Überschriften, Bilder und Links mit der `{ }`-Notation um IDs, Hilfsklassen oder Barrierefreiheits-Attribute. Aus Sicherheitsgründen erlaubt `docmd` die Attribute `id`, `class`, `target`, `rel`, `title`, `alt`, `width`, `height`, `loading`, `decoding`, `data-*` und `aria-*`.

### Element-IDs

Weise einer beliebigen Überschrift eine explizite Anker-ID zu:

```markdown
## Performance-Benchmarks {#benchmarks-2026}
```

### CSS-Hilfsklassen

Wende Styling-Klassen direkt in Markdown an:

```markdown
![Zentriertes Diagramm](/assets/diagram.webp){.size-medium .align-centre}
```

### Links im Button-Stil

Gestalte jeden gewöhnlichen Markdown-Link mit `.docmd-button` als Schaltfläche:

```markdown
[Neuestes Release herunterladen](#download){.docmd-button}
```

## Fußnoten

Füge Quellenangaben oder Randnotizen an beliebiger Stelle im Text hinzu; `docmd` sammelt und nummeriert sie automatisch am Seitenende:

```markdown
Die Build-Pipeline speichert inkrementelle Fingerprints in `.docmd/`.[^1]

[^1]: Lösche `.docmd/` oder übergib `--no-cache`, um einen vollständigen Neuaufbau zu erzwingen.
```

Die Build-Pipeline speichert inkrementelle Fingerprints in `.docmd/`.[^1]

[^1]: Lösche `.docmd/` oder übergib `--no-cache`, um einen vollständigen Neuaufbau zu erzwingen.

## Definitionslisten

Formatiere Glossare und kurze Begriffserklärungen mit einer durch Doppelpunkt eingeleiteten Definitionszeile:

```markdown
Frontmatter
: YAML-Metadaten zwischen `---`-Zeilen am Anfang einer Markdown-Datei.

Workspace
: Eine Multi-Projekt-Stammkonfiguration, die mehrere Websites in einen gemeinsamen Ausgabeordner kompiliert.
```

Frontmatter
: YAML-Metadaten zwischen `---`-Zeilen am Anfang einer Markdown-Datei.

Workspace
: Eine Multi-Projekt-Stammkonfiguration, die mehrere Websites in einen gemeinsamen Ausgabeordner kompiliert.

## Globale Abkürzungen

Definiere eine Abkürzung einmal an beliebiger Stelle auf der Seite; jedes Vorkommen erhält automatisch ein barrierefreies `<abbr>`-Tooltip:

```markdown
*[SPA]: Single Page Application
Der docmd-Router bietet ein SPA-Leseerlebnis auf Basis von statischem HTML.
```

*[SPA]: Single Page Application
Der docmd-Router bietet ein SPA-Leseerlebnis auf Basis von statischem HTML.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Container-Übersicht" url:"../containers/index.md" icon:"blocks" description:"Entdecke alle integrierten strukturierten Markdown-Container." /:::
    :::
    ::: grid
        ::: tile "MDX-Komponenten" url:"../mdx.md" icon:"component" description:"Schreibe JSX-Komponenten und isolierte Ausdrücke in .md- und .mdx-Dateien." /:::
    :::
:::
