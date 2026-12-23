---
title: "Dateibaum"
description: "Stelle übersichtliche Verzeichnis- und Projektstrukturen aus eingerückten Markdown-Listen in docmd dar."
---

Der Container `filetree` verwandelt gewöhnliche eingerückte Markdown-Listen in visuelle Projektstrukturen mit Ordner-, Code- und Dokument-Icons, Einrückungslinien, hervorgehobenen Einträgen und rechtsbündig ausgerichteten Kommentaren.

## Container-Syntax

```markdown
::: filetree "Projektstruktur"
- docs/ # Dokumentationsverzeichnis
  - **index.md** # Startseite (hervorgehoben)
  - guides/
    - quickstart.md
    - configuration.md
  - ... # Weitere Dateien
- assets/
  - logo.svg
- docmd.config.json # Seiten-Manifest
:::
```

## Optionen & Formatierungsregeln

| Muster / Option | Ergebnis |
| :--- | :--- |
| `::: filetree "Titel"` | Optionale Kopfzeile mit Titel (lass den Titel weg, um einen rahmenlosen, minimalistischen Baum zu erhalten). |
| Nachgestelltes `/` oder verschachtelte Einträge | Wird als Ordner mit eingefärbtem Ordner-Icon dargestellt. |
| Code-Dateiendungen (`.ts`, `.js`, `.json`, `.rs`, `.py`, `.yml`, `.css` usw.) | Wird mit einem eigenen Code-Datei-Icon dargestellt. |
| `**name**` oder `*name*` | Hebt die Zeile in der Akzentfarbe des aktiven Templates hervor (funktioniert bei Dateien und Ordnern). |
| `# comment` | Zeigt rechts in der Zeile eine ausgerichtete, dezente Anmerkung an. |
| `...` | Zeigt eine dezente Auslassungszeile für weggelassene Dateien auf derselben Ebene an. |

## Live-Beispiele

### Projektbaum mit Titel, Hervorhebungen & Anmerkungen

::: filetree "Workspace-Struktur"
- docs/ # Markdown-Quelldateien
  - **index.md** # Einstiegspunkt
  - **content/** # Hervorgehobener Ordner
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
      - colors.md
  - ... # Weitere Seiten
- assets/
  - logo.svg
- scripts/
  - build.ts # TypeScript-Hilfsskript
- docmd.config.json # Konfigurations-Manifest
:::

### Minimalistischer Baum ohne Titel

::: filetree
- src/
  - index.ts
  - **router.ts** # Haupteinstiegspunkt
- package.json
- README.md
:::
