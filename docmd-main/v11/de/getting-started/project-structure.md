---
title: "Projektstruktur"
description: "Wie docmd Ordner, Markdown-Dateien, statische Assets und Workspaces in saubere URLs und Navigation abbildet."
type: concept
---

`docmd` behandelt dein Dateisystem als zentrale Wahrheitsquelle. Ordner werden zu URL-Segmenten, Markdown-Dateien zu sauberen Routen ohne `.html`-Endung, und gemeinsame Assets werden nach einer klaren Kaskade aufgelöst.

## Standard-Projektstruktur

Der Befehl `npx @docmd/core init` legt eine aufgeräumte Projektstruktur an, die Markdown-Inhalte, statische Assets, Konfiguration und generierte Ausgabe sauber voneinander trennt:

::: filetree "Standardprojekt"
my-docs/
  docs/ # Markdown-Quelldateien (Standard für src)
    index.md # Startseite -> /
    getting-started.md # Seite -> /getting-started/
  public/ # Automatisch erkannte statische Root-Dateien (CNAME, robots.txt)
  assets/ # Web-Assets, die nach site/assets/ gespiegelt werden
    css/ # Eigene Stylesheets
    js/ # Eigene Browser-Skripte
    images/ # Logos, Diagramme und Titelbilder
  **docmd.config.json** # Zentrale Konfiguration mit $schema-Validierung
  .docmd/ # Inkrementeller Build-Cache (in .gitignore)
  site/ # Produktions-Build-Ausgabe (in .gitignore)
  package.json
:::

::: callout info "Erkennung der Konfigurationsdatei" icon:settings
`docmd` sucht in dieser Reihenfolge nach der Konfiguration: `docmd.config.jsonc`, `docmd.config.json`, `docmd.config.ts`, `docmd.config.js`, `docmd.config.mjs` und `config.js`. Nutze `docmd.config.json` oder `docmd.config.ts` für Schema-Validierung und Autovervollständigung im Editor.
:::

## Zuordnung von Verzeichnissen und URLs

Jede Markdown-Datei innerhalb von `src` wird zu einer sauberen Verzeichnis-URL kompiliert:

| Quelldatei | Ausgabe-URL | Zweck |
| :--- | :--- | :--- |
| `docs/index.md` | `/` | Startseite im Root |
| `docs/api.md` | `/api/` | Seite auf oberster Ebene |
| `docs/guides/setup.md` | `/guides/setup/` | Seite in einem Unterabschnitt |
| `docs/guides/index.md` | `/guides/` | Übersichtsseite eines Abschnitts |

Enthält eine Seite kein `title`-Feld im YAML-Frontmatter, liest `docmd` automatisch die erste `H1`-Überschrift aus (gesteuert über `autoTitleFromH1`, standardmäßig aktiviert).

## Struktur eines Multi-Projekt-Workspaces

Um mehrere Dokumentationsprojekte (etwa Kernprodukt, SDKs und Template-Demos) unter einer Domain und in einem einzigen `site/`-Build zu veröffentlichen, legst du eine zentrale `docmd.config.json` oberhalb deiner Projektordner an:

::: filetree "Workspace-Monorepo"
my-docs-hub/
  **docmd.config.json** # Zentrale Workspace-Konfiguration und gemeinsame Standards
  assets/ # Gemeinsame Assets, die von allen Projekten geerbt werden
    css/
    images/
  main-docs/ # Hauptprojekt (prefix: "/")
    docmd.config.json # Projektspezifische Überschreibungen
    index.md
  sdk-docs/ # Zweites Projekt (prefix: "/sdk")
    docmd.config.json # Projektspezifische Überschreibungen
    index.md
  site/ # Eine gemeinsame, gebündelte Ausgabe (/ und /sdk/)
:::

### Vererbungsregeln im Workspace

- **Kaskadierende Konfiguration**: Schlüssel auf Root-Ebene wie `template`, `cloud`, `layout.banners` und `plugins` dienen als Standardwerte. Jedes Unterprojekt überschreibt nur das, was abweicht.
- **Asset-Priorität**: Gemeinsame Dateien im Root-Verzeichnis `assets/` stehen überall zur Verfügung. Bei identischem Pfad hat eine lokale Datei im `assets/`-Ordner des jeweiligen Projekts Vorrang.
- **Gebündelte Ausgabe**: Ein einziger Lauf von `docmd build` kompiliert alle Projekte in `./site/`, inklusive einheitlichem Projektwechsel und ganz ohne Reverse-Proxy-Routing.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Workspaces konfigurieren" url:"../configuration/workspaces.md" icon:"layers" description:"Konfiguriere Projektgruppen, versteckte Demos und den Projektumschalter." /:::
    :::
    ::: grid
        ::: tile "Asset-Verwaltung" url:"../theming/assets-management.md" icon:"image" description:"Verwalte Root-Dateien in public/, gespiegelte Assets und statische Pfade." /:::
    :::
    ::: grid
        ::: tile "Frontmatter" url:"../content/frontmatter.md" icon:"file-text" description:"Steuere Seitentitel, Layouts, Metadaten und Sichtbarkeit." /:::
    :::
:::
