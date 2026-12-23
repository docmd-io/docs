---
title: "Zero-Config-Standards"
description: "Starte docmd ganz ohne Konfigurationsdatei: automatische Erkennung von Markdown-Ordnern, generierte Seitenleisten-Navigation, H1-Titel, Offline-Suche und Standard-Theme."
type: concept
---

`docmd` läuft sofort in jedem Verzeichnis mit Markdown-Dateien, ganz ohne `docmd.config.json`. Ein Aufruf von `npx @docmd/core dev` oder `npx @docmd/core build` findet automatisch deinen `.md`-Ordner, baut eine verschachtelte Seitenleisten-Navigation auf, erstellt die Offline-Suche mit MiniSearch, erzeugt `llms.txt`- und OKF-Bundles und legt inkrementelle Build-Caches in `.docmd/` ab.

## Automatische Erkennungsreihenfolge

Wenn keine Konfigurationsdatei vorhanden ist, wendet `docmd` automatisch folgende Heuristiken an:

::: steps
1. **Quellverzeichnis**: Prüft nacheinander `docs/`, `src/docs/`, `documentation/`, `content/` und fällt auf das aktuelle Verzeichnis (`.`) zurück.
2. **Versionen und Sprachen**: Erkennt Versionsordner (`v1`, `v09`) und zweibuchstabige Sprachordner (`en`, `de`, `es`, `zh`).
3. **Seitenleisten-Navigation**: Baut aus deiner Ordnerstruktur einen verschachtelten Baum auf und wandelt Dateinamen in lesbare Titel um (`getting-started.md` wird zu `Getting Started`).
4. **Statische Root-Dateien**: Erkennt `public/` (oder `static/`) und kopiert Root-Dateien wie `CNAME` oder `robots.txt` direkt nach `site/`.
:::

## Empfohlene Ordnerkonventionen

- **Dateinamen mit Bindestrich**: Verwende kleingeschriebene Namen mit Bindestrichen (`quick-start.md`) für saubere URLs und gut lesbare Seitenleisten-Titel.
- **Bereichs-Übersichten**: Lege in jedem Unterordner eine `index.md` ab, die als Startseite dieses Bereichs dient.
- **Statische Root-Assets**: Lege `CNAME`, `robots.txt` oder Verifizierungsdateien in `public/` ab.
- **Saubere Build-Ausgabe**: Kompilierte Dateien landen in `./site/` und der inkrementelle Cache in `./.docmd/` (beide standardmäßig ignoriert).

## Referenz der Standardwerte

### Standards auf oberster Ebene

| Eigenschaft | Standard | Beschreibung |
| :--- | :--- | :--- |
| `template` | `"default"` | Integriertes Default-UI-v2-Template (`@docmd/ui`). |
| `engine` | `"js"` | Reine Node.js-Ausführungs-Engine (`@docmd/engine-js`). |
| `minify` | `true` | Minifiziert erzeugte CSS-, JS- und HTML-Ausgaben. |
| `autoTitleFromH1` | `true` | Liest die erste `# H1`-Überschrift als Titel aus, wenn `title` im Frontmatter fehlt. |
| `autoNav` | `true` | Generiert automatisch die Seitenleisten-Navigation, wenn `navigation` nicht angegeben ist. |
| `copyCode` | `true` | Fügt Codeblöcken eine Kopieren-Schaltfläche hinzu. |
| `pageNavigation` | `true` | Zeigt Links zur vorherigen und nächsten Seite am Ende von Dokumentationsseiten an. |
| `static` | Auto (`public/`) | Kopiert `public/` in den Site-Root; mit `false` deaktivierbar. |

### Standards für Layout, Theme und Footer

| Eigenschaft | Standard | Beschreibung |
| :--- | :--- | :--- |
| `theme.palette` | `"default"` | Basis-Farbpalette des Templates. |
| `theme.font` | `"default"` | Standard-Typografie-Preset (`default`, `editorial`, `geometric`, `mono`). |
| `theme.appearance` | `"system"` | Übernimmt die Hell-/Dunkel-Einstellung des Betriebssystems (`system`, `light`, `dark`). |
| `theme.codeHighlight` | `true` | Build-Time-Syntax-Highlighting über `lite-hl`. |
| `layout.spa` | `true` | Clientseitige SPA-Navigation ohne komplettes Neuladen. |
| `layout.transitions` | `true` | GPU-beschleunigte `115ms`-Einblendung beim Seitenwechsel. |
| `layout.breadcrumbs` | `true` | Kontextuelle Breadcrumbs über Seitentiteln. |
| `layout.optionsMenu.position` | `"header"` | Platziert Suche und Theme-Umschalter im oberen Header. |
| `layout.footer.style` | `"minimal"` | Einzeiliger Footer mit Copyright, Ausgabe-Links (`llms.txt`, `OKF`, `Sitemap`, `RSS`) und Branding. |

### Opt-in-Funktionen

Diese Funktionen liefern keinerlei Client-Assets aus, solange sie nicht konfiguriert sind:

| Eigenschaft | Standard | Leitfaden |
| :--- | :--- | :--- |
| `cloud` | `{ projectId: "", assistant: false }` | [Cloud Relay](./cloud.md) |
| `cookie` | `null` | [Cookie-Einwilligung](./cookie-consent.md) |
| `layout.banners` | `null` | [Site-Banner](./site-banner.md) |
| `layout.menubar` | `null` | [Menüleiste](./menubar.md) |
| `layout.focusMode` / `layout.print` | `false` | [Layout & UI](./layout-ui.md) |
| `plugins.search.semantic` | `false` | [Search-Plugin](../plugins/search.md) |

## Konfiguration mit init anlegen

Führe `npx @docmd/core init` aus, um eine sofort editierbare `docmd.config.json` mit `$schema`, `template`, `theme` und einem `cloud`-Block auf oberster Ebene zu erzeugen.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Allgemeine Konfiguration" url:"./index.md" icon:"settings" description:"Vollständige Referenz für docmd.config.json und TypeScript defineConfig." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"./cloud.md" icon:"cloud" description:"Verbinde deine statische Seite mit Cloud Relay für KI ohne eigenes Backend." /:::
    :::
:::
