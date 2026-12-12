---
title: "Dateibaum (Filetree)"
description: "Visualisieren Sie Verzeichnis- und Projektstrukturen direkt aus eingerückten Markdown-Listen in docmd."
---

Der `filetree`-Container wandelt eingerückte Markdown-Listen in übersichtliche Projektstrukturen mit Ordner- und Datei-Icons, Führungslinien, Hervorhebungen und rechtsbündigen Kommentaren um.

## Container-Syntax

```markdown
::: filetree "Projektstruktur"
- docs/ # Dokumentations-Root
  - **index.md** # Startseite (hervorgehoben)
  - guides/
    - quickstart.md
    - configuration.md
  - ... # Weitere Dateien
- assets/
  - logo.svg
- docmd.config.json # Konfiguration
:::
```

## Formatierungsregeln

| Muster | Darstellung |
| :--- | :--- |
| Abschließendes `/` oder Unterpunkte | Wird als Ordner mit Ordner-Icon dargestellt. |
| `**name**` oder `*name*` | Hebt den Eintrag in der Akzentfarbe des Templates hervor. |
| `# Kommentar` | Zeigt einen dezenten Kommentar rechts neben dem Eintrag an. |
| `...` | Zeigt eine dezente Auslassungszeile für weitere Dateien an. |

## Live-Beispiel

::: filetree "Workspace-Aufbau"
- docs/ # Markdown-Quellen
  - **index.md** # Einstiegspunkt
  - content/
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
  - ... # Weitere Seiten
- assets/
  - logo.svg
- docmd.config.json # Konfigurationsdatei
:::
