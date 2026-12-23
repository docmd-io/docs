---
title: "Layout & UI-Zonen"
description: "Konfiguriere Header, Titelformatierung, Seitenaktions-Pills, das TOC-Utility-Dock, Tastaturkürzel, den Fokusmodus, das Optionsmenü und den Footer."
type: reference
---

Jede `docmd`-Seite besteht aus sechs Layout-Zonen, die unter `layout` in `docmd.config.json` konfiguriert werden: Menüleiste, Header, Seitenleiste, Inhaltsbereich, Inhaltsverzeichnis (TOC) und Footer.

## Header und Titelformatierung

Steuere die Sichtbarkeit des oberen Headers, Breadcrumbs und Trennzeichen im Browser-`<title>`:

```json "docmd.config.json"
{
  "layout": {
    "header": { "enabled": true },
    "breadcrumbs": true,
    "titleSeparator": "-",
    "titleAppend": true
  }
}
```

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `layout.header.enabled` | `boolean` | `true` | Blendet die dauerhafte obere Header-Leiste ein oder aus. |
| `layout.breadcrumbs` | `boolean` | `true` | Zeigt hierarchische Breadcrumbs über den Seitentiteln an. |
| `layout.titleSeparator` | `string` | `"-"` | Trennzeichen, das mit Leerzeichen zwischen Seitentitel und Website-Titel eingefügt wird. |
| `layout.titleAppend` | `boolean` | `true` | Hängt den globalen Website-Titel an `<title>` und Social-Cards an. |
| `layout.spa` | `boolean` | `true` | Aktiviert clientseitiges SPA-Routing ohne komplettes Neuladen. |
| `layout.transitions` | `boolean` | `true` | Aktiviert weiche Deckkraft-Übergänge zwischen Seiten. |

Verwende `hideTitle: true` oder `titleAppend: false` im Frontmatter, um einzelne Seiten gezielt zu überschreiben.

## Seitenaktionen und Kopier-Widgets

Über jedem Artikel im Default-Template klappen kompakte Aktions-Pills beim Darüberfahren aus und bieten **Kopieren** (Markdown, KI-Kontext, Seiten-URL), **Exportieren** (`.md`, `.txt`, `.json`, Drucken/PDF) sowie **KI fragen** (direkte Prompt-Links für **ChatGPT**, **Claude**, **Gemini**, **Grok**, **Cursor** und **GitHub Copilot**):

```json "docmd.config.json"
{
  "layout": {
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true,
      "aiShare": true
    },
    "print": false
  }
}
```

- `copyWidgets.enabled`: Deaktiviert die gesamte Aktionszeile, wenn auf `false` gesetzt.
- `copyWidgets.raw` / `context` / `aiShare`: Schaltet einzelne Menüaktionen ein oder aus.
- `print`: Standardmäßig deaktiviert; bei `true` erscheint eine Drucken-/PDF-Aktion neben den Kopier-Widgets und im Fokusmodus.

## TOC-Utility-Dock

Auf Desktop-Viewports (`> 1240px`) verankert das rechte TOC-Rail im Default-Template unten ein Utility-Dock mit folgenden Elementen:

- **Zuletzt aktualisiert**: Dreht sich direkt vor Ort um und zeigt eine Liste **Letzte Commits**, bereitgestellt von `@docmd/plugin-git`.
- Schnellaktionen für **Diese Seite bearbeiten** und **Nach oben scrollen**.
- **Angedockte KI-Prompt-Leiste**: Sobald `cloud.assistant` oder `plugins.ai` aktiv ist, dockt der Assistent sauber am unteren Rand des TOC-Rails an und öffnet sich nach oben als Chat-Popover.

## Tastaturkürzel

Die integrierte Tastaturnavigation funktioniert in den Templates Default, Classic und Summer und ignoriert Eingaben automatisch, solange in Formularfeldern oder geöffneten Dialogen getippt wird:

| Tastaturkürzel | Aktion |
| :--- | :--- |
| <kbd>?</kbd> | Übersicht der Tastaturkürzel öffnen oder schließen |
| <kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd> | Suchdialog öffnen |
| <kbd>Cmd/Ctrl</kbd>+<kbd>I</kbd> | KI-Assistenten fokussieren oder öffnen |
| <kbd>[</kbd> | Seitenleiste ein- oder ausklappen |
| <kbd>T</kbd> | Zwischen hellem und dunklem Modus wechseln |
| <kbd>←</kbd> / <kbd>→</kbd> | Zur vorherigen / nächsten Seite navigieren |
| <kbd>G</kbd> dann <kbd>T</kbd> | Nach oben scrollen |
| <kbd>Alt</kbd>+<kbd>F</kbd> | Fokusmodus umschalten (sofern aktiviert) |
| <kbd>Esc</kbd> | Aktiven Dialog, Menü oder Fokusmodus schließen |

## Fokusmodus

Der Fokusmodus blendet Seitenleisten, Header, TOC-Rails und schwebende Widgets für ablenkungsfreies Lesen aus:

```json "docmd.config.json"
{
  "layout": {
    "focusMode": true
  }
}
```

Standardmäßig deaktiviert (`false`). Ist er aktiviert, erscheint ein Schalter im Optionsmenü, und <kbd>Alt</kbd>+<kbd>F</kbd> startet den Fokusmodus mit einer minimalen schwebenden Toolbar (Drucken sofern aktiviert, Theme-Umschalter und Beenden).

## Optionsmenü

`layout.optionsMenu` platziert globale Steuerelemente (**Suche**, **Theme-Umschalter**, **Fokusmodus** und **Sponsor**):

```json "docmd.config.json"
{
  "layout": {
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true,
        "focusMode": false,
        "sponsor": "https://github.com/sponsors/docmd-io"
      }
    }
  }
}
```

Gültige Werte für `position`: `"header"` (Standard), `"menubar"`, `"sidebar-top"` oder `"sidebar-bottom"`. Ist die gewählte Zielzone deaktiviert, wandern die Steuerelemente automatisch nach `"sidebar-top"`.

## Footer-Bereich

Wähle zwischen `minimal` (einzeilige Leiste, Standard) und `complete` (mehrspaltiges Verzeichnis):

```json "docmd.config.json"
{
  "layout": {
    "footer": {
      "style": "complete",
      "description": "Documentation built with docmd.",
      "copyright": "© 2026 Acme Inc.",
      "branding": true,
      "outputLinks": true,
      "columns": [
        {
          "title": "Community",
          "links": [
            { "text": "GitHub", "url": "https://github.com/docmd-io/docmd", "external": true }
          ]
        }
      ]
    }
  }
}
```

Setze `"outputLinks": false`, um die automatischen maschinenlesbaren Footer-Pills (`llms.txt`, `OKF`, `Sitemap`, `RSS`) auszublenden.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Menüleisten-Konfiguration" url:"./menubar.md" icon:"panel-top" description:"Konfiguriere linke Links, verschachtelte Dropdowns und rechte Icon-Steuerelemente." /:::
    :::
    ::: grid
        ::: tile "Navigations-Konfiguration" url:"./navigation.md" icon:"list-tree" description:"Strukturiere Seitenleistengruppen, Badges und Breadcrumbs." /:::
    :::
    ::: grid
        ::: tile "Site-Banner" url:"./site-banner.md" icon:"megaphone" description:"Platziere Ankündigungsleisten sowie Kartenbanner in Seitenleiste oder TOC." /:::
    :::
:::
