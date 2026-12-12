---
title: "Dateibaum"
description: "Visuelle Verzeichnis- und Projektstrukturen aus eingerückten Markdown-Listen in docmd."
---

Der `filetree`-Container verwandelt eingerückte Markdown-Listen in übersichtliche Verzeichnisbäume mit Ordner-, Code- und Datei-Icons, Einrückungslinien, hervorgehobenen Einträgen und rechtsbündigen Kommentaren.

## Formatierungsregeln

| Muster / Option | Ergebnis |
| :--- | :--- |
| `::: filetree "Titel"` | Optionale Titelzeile (ohne Titel entsteht ein minimalistischer Baum). |
| Abschließendes `/` oder Unterpunkte | Wird als Ordner mit Ordner-Icon dargestellt. |
| Code-Endungen (`.ts`, `.js`, `.json`, `.rs`, `.py`, `.css`) | Erhalten automatisch ein Code-Datei-Icon. |
| `**name**` oder `*name*` | Hebt die Zeile mit der Template-Akzentfarbe hervor. |
| `# kommentar` | Zeigt eine gedimmte Notiz rechts neben dem Eintrag an. |
| `...` | Platzhalterzeile für ausgelassene Dateien. |

## Live-Beispiele

### Projektstruktur mit Titel und Hervorhebungen

::: filetree "Workspace-Struktur"
- docs/ # Markdown-Quellen
  - **index.md** # Startseite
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
  - build.ts # TypeScript-Skript
- docmd.config.json # Konfiguration
:::

### Minimaler Baum ohne Titel

::: filetree
- src/
  - index.ts
  - **router.ts** # Haupteinstiegspunkt
- package.json
- README.md
:::
