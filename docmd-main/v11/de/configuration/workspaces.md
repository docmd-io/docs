---
title: "Multi-Projekt-Workspaces"
description: "Kompiliere mehrere eigenständige Dokumentationsprojekte, Bibliotheken und Template-Demos in eine einheitliche Website mit gemeinsamen Assets und Projektumschalter."
type: guide
---

Workspaces kompilieren mehrere Dokumentationsprojekte aus einem einzigen Repository in einen gemeinsamen `site/`-Build unter eigenen URL-Präfixen (zum Beispiel `/`, `/sdk/`, `/cli/`). Jedes Projekt erbt die Root-Standards und überschreibt nur das, was es benötigt.

![Architektur eines Multi-Projekt-Workspaces](/assets/images/blog/multi-repo-workspaces.webp){.size-large .align-centre}

## Verzeichnisaufbau

::: filetree "Workspace-Repository"
my-docs/
  assets/ # Gemeinsame Logos, CSS und Bilder, die alle Projekte erben
  main-docs/
    docmd.config.json # Projektbezogene Überschreibungen
    index.md
  sdk-docs/
    docmd.config.json
    index.md
  **docmd.config.json** # Root-Workspace-Manifest
  package.json
:::

## Workspace-Konfiguration

Deklariere Projekte unter dem Root-Schlüssel `workspace` in deiner Root-`docmd.config.json`. Jeder Root-Schlüssel (`template`, `theme`, `cloud`, `layout.banners`, `plugins`) dient als Fallback-Standard für alle Projekte:

```json "docmd.config.json"
{
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "prefix": "/", "src": "main-docs", "title": "Docs", "tag": "v0.11" }
      ],
      "Libraries": [
        { "prefix": "/sdk", "src": "sdk-docs", "title": "SDK Reference" }
      ],
      "Demos": [
        { "prefix": "/demo-dark", "src": "demos/dark", "title": "Dark Demo", "hidden": true }
      ]
    }
  },
  "template": "default",
  "theme": { "appearance": "system", "palette": "default" }
}
```

### Workspace-Optionen

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `workspace.projects` | `object \| array` | Erforderlich | Gruppierte Map (`{ "Group": [...] }`), flaches Array oder `[{ group, items }]`. Genau ein Projekt muss `prefix: "/"` besitzen. |
| `workspace.assets` | `string` | `"assets"` | Gemeinsamer Assets-Ordner, den jedes Projekt erbt. |
| `workspace.switcher.enabled` | `boolean` | `true` | Zeigt das Projektumschalter-Dropdown an, sobald zwei oder mehr Projekte existieren. |
| `workspace.switcher.position` | `string` | `"sidebar-top"` | Platzierung: `"sidebar-top"`, `"sidebar-bottom"`, `"options-menu"` oder `"header"`. |
| `workspace.switcher.showPath` | `boolean` | `false` | Zeigt URL-Routenpräfixe neben den Projekttiteln im Umschalter-Dropdown an (Alias: `showPrefix`). Standardmäßig werden nur saubere Titel gezeigt. |

### Felder eines Projekteintrags

| Feld | Typ | Erforderlich | Beschreibung |
| :--- | :--- | :---: | :--- |
| `prefix` | `string` | Ja | Eindeutiges URL-Routenpräfix (`"/"` für das Root-Projekt). |
| `src` | `string` | Ja | Relativer Ordner mit Projektinhalten und optionaler `docmd.config.json`. |
| `title` | `string` | Nein | Anzeigename im Projektumschalter. |
| `icon` | `string` | Nein | Optionaler Lucide-Icon-Name. |
| `tag` | `string \| object` | Nein | Status-Badge (zum Beispiel `"beta"` oder `{ "text": "New", "color": "green" }`; Alias: `badge`). |
| `hidden` | `boolean` | Nein | Kompiliert das Projekt regulär, listet es aber nur dann im Umschalter auf, wenn es gerade aktiv ist. |

## Konfigurationskaskade

Einstellungen werden in drei Ebenen von niedrigster zu höchster Priorität aufgelöst:

1. **Root-Workspace `docmd.config.json`**: Globale Standards für alle Projekte.
2. **Unterprojekt `docmd.config.json`**: Überschreibt Root-Einstellungen für das jeweilige Projekt.
3. **Unterprojekt `navigation.json`**: Hat immer Vorrang für die Seitenleiste dieses Projekts.

## Gemeinsame Assets und Build-Workflow

Gemeinsame Dateien im Root-Ordner `assets/` werden in jeden Build kopiert; eine lokale Datei im `assets/`-Ordner eines Unterprojekts mit demselben relativen Pfad überschreibt die gemeinsame Datei.

::: code-group
```bash [Entwicklung]
npx @docmd/core dev
```
```bash [Produktions-Build]
npx @docmd/core build
```
:::

Während `dev` löst das Bearbeiten einer Datei einen gezielten Rebuild nur für das betroffene Projekt aus. Bei `build` laufen alle Projekte im Root-Ausgabeverzeichnis `out` (`site/`) zusammen.

## Einschränkungen

- Genau ein Projekt muss `prefix: "/"` deklarieren.
- Jedes Projekt muss ein eindeutiges `prefix` besitzen.
- Konfiguriere `out` ausschließlich in der Root-`docmd.config.json`, nicht in Unterprojekt-Konfigurationen.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Versionierung" url:"./versioning.md" icon:"git-branch" description:"Kombiniere mehrversionige Docs in jedem beliebigen Workspace-Projekt." /:::
    :::
    ::: grid
        ::: tile "Blog-Guide zu Workspaces & i18n" url:"../blog/multi-repo-workspaces.md" icon:"newspaper" description:"Erfahre, wie docs.docmd.io Workspaces, Versionen und 4 Sprachen kombiniert." /:::
    :::
:::
