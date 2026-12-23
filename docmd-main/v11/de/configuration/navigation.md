---
title: "Navigation"
description: "Strukturiere die Seitenleisten-Navigation, ordne Kategorien und konfiguriere Icons für Lesende und Suchmaschinen in docmd."
---

`docmd` gibt dir volle Kontrolle über die Navigationshierarchie deiner Website. Eine klar strukturierte Seitenleiste schafft eine logische Lesereihenfolge und verbessert sowohl die Single-Page-Application-(SPA-)Bedienung als auch die Indexierbarkeit durch Suchmaschinen.

## Das Navigationsschema

Das `navigation`-Array in `docmd.config.json` steuert die Seitenleiste. Jedes Objekt steht für einen direkten Seitenlink oder eine verschachtelte Kategoriegruppe:

```json "docmd.config.json"
{
  "navigation": [
    { "title": "Overview", "path": "/", "icon": "home" },
    { "title": "Quick Start", "path": "/getting-started/quick-start", "icon": "rocket" }
  ]
}
```

## Unterstützte Link-Eigenschaften

Jeder Eintrag im `navigation`-Array unterstützt folgende Eigenschaften:

| Eigenschaft | Typ | Erforderlich | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | `String` | Ja | Menübeschriftung in der Seitenleiste. |
| `path` | `String` | Nein | Ziel-URL-Route. Relative lokale Pfade müssen mit einem führenden Schrägstrich (`/`) beginnen. |
| `icon` | `String` | Nein | Name eines beliebigen [Lucide-Icons](external:https://lucide.dev/icons) in kebab-case (z. B. `git-branch`). |
| `children` | `Array` | Nein | Array verschachtelter Navigationseinträge für ein Untermenü. |
| `collapsible`| `Boolean`| Nein | Ermöglicht bei `true` das Auf- und Zuklappen von Kategoriegruppen. |
| `external` | `Boolean`| Nein | Öffnet bei `true` das Linkziel in einem neuen Browser-Tab. |
| `badge` | `String \| Object` | Nein | Pill-Badge oder HTTP-Methoden-Tag am rechten Rand (Alias: `tag`). |

## Navigationsgruppen organisieren

Strukturiere deine Seitenleiste mit zwei bewährten Gruppierungsmustern:

### Interaktive Kategorie-Header (Übersichtsseite + Untereinträge)

Gib neben `children` auch einen `path` für einen Kategoriebereich an. Ein Klick auf den Header öffnet die Übersichtsseite und klappt die Untereinträge auf oder zu:

```json "docmd.config.json"
{
  "title": "Cloud Services",
  "path": "/cloud/overview", 
  "children": [
    { "title": "AWS Setup", "path": "/cloud/aws" },
    { "title": "GCP Setup", "path": "/cloud/gcp" }
  ]
}
```

### Statische Kategorie-Überschriften (Nur Gruppentitel)

Lasse die Eigenschaft `path` weg. Die Kategorie-Überschrift dient dann als nicht klickbarer Titel zur Gruppierung zusammengehöriger Links:

```json "docmd.config.json"
{
  "title": "Formatting & Elements",
  "icon": "layout-grid",
  "children": [
    { "title": "Syntax Guide", "path": "/content/syntax" },
    { "title": "Rich Containers", "path": "/content/containers" }
  ]
}
```

## Kontextuelle Breadcrumbs

Die Engine ermittelt kontextuelle Breadcrumbs für jede Seite dynamisch und zeigt sie oberhalb des Haupt-Seitenheaders an:

- **Automatische Pfadverfolgung**: Die Engine verfolgt die aktive Route durch den Navigationsbaum, um die Breadcrumb-Segmente aufzubauen.
- **Indikator für die aktive Seite**: Das aktuelle Dokument wird als nicht verlinktes letztes Element angezeigt.
- **Responsives Layout**: Breadcrumbs passen sich automatisch an schmale mobile Bildschirme an.

Um Breadcrumbs global zu deaktivieren, passe `layout.breadcrumbs` an:

```json "docmd.config.json"
{
  "layout": {
    "breadcrumbs": false
  }
}
```

## Kaskadierende Navigationsauflösung

`docmd` nutzt ein kaskadierendes „Nächstgelegene Datei gewinnt“-Prinzip. So können versionierte oder lokalisierte Unterordner eigene Seitenleisten definieren, ohne globale Einstellungen zu duplizieren:

```text
my-project/
├── docmd.config.json         [Ebene 3: Globale Config] - Standard-Fallback
├── docs-v1.0/ 
│   ├── navigation.json       [Ebene 2: Versions-Navigation] - Überschreibt Global
│   └── zh/
│       └── navigation.json   [Ebene 1: Sprach-Navigation] - Höchste Priorität
```

1. **Ebene 1 (Sprachspezifisch)**: Eine `navigation.json` in einem Sprachordner überschreibt die Navigation für diese Sprache und Version.
2. **Ebene 2 (Versionsspezifisch)**: Eine `navigation.json` in einem Versionsordner überschreibt die globale Navigation für genau dieses Release.
3. **Ebene 3 (Globale Basis)**: Das `navigation`-Array in `docmd.config.json` dient als Basis-Fallback.

### Ausfallsicherung gegen defekte Links

Bei der Fallback-Auflösung auf Ebene 2 oder 3 prüft die Engine, ob die Ziel-Dateien tatsächlich existieren. Nicht vorhandene Pfade werden automatisch aus der gerenderten Seitenleiste herausgefiltert.

## Integration des Icon-Systems

`docmd` bindet den vollständigen **Lucide-Icon**-Satz nativ ein. Gib einfach einen offiziellen Lucide-Icon-Namen in kebab-case an (z. B. `settings`, `folder-open`, `book-marked`).

::: callout tip "Seitenleisten-Titel für KI-Engines optimieren" icon:sparkles
Halte Seitenleisten-Titel klar und prägnant. Ein sauber strukturierter Navigationsbaum hilft KI-Agenten, deine Dokumentationsstruktur über den generierten `llms.txt`-Endpunkt effizient zu erfassen.
:::

## Navigations-Badges & HTTP-Methoden-Tags

Hänge ein `badge` (oder `tag`) an jeden beliebigen Eintrag in `navigation.json`, um neue Seiten, Beta-Funktionen oder HTTP-Methoden in den Templates Default, Classic und Summer hervorzuheben:

```json "navigation.json"
[
  { "title": "Blog", "path": "/blog/", "badge": "New" },
  { "title": "List Users", "path": "/api/users", "badge": "GET" },
  { "title": "Create User", "path": "/api/create", "badge": "POST" },
  { "title": "Delete User", "path": "/api/delete", "badge": "DELETE" },
  { "title": "Custom Color", "path": "/v2", "badge": { "text": "v2", "color": "#e11d48" } }
]
```

- **Automatisches Styling für HTTP-Methoden**: `GET` (grün), `POST` (blau), `PUT`/`PATCH` (amber), `DELETE` (rot) und `WS`/`SSE` (violett) werden automatisch als Monospace-Methoden-Tags gerendert.
- **Vordefinierte & eigene Farben**: Übergib `{ "text": "Beta", "color": "purple" }` mit `accent`, `green`, `blue`, `amber`, `red`, `purple`, `gray` oder einer beliebigen `#hex`-Farbe.
