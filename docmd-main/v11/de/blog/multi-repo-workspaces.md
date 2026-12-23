---
title: "Einen Multi-Projekt-Docs-Hub mit Workspaces, Versionen und i18n betreiben"
description: "Kombiniere Workspace-Projekte, Release-Versionierung, Mehrsprachigkeits-Fallbacks, Tag-Badges und ausgeblendete Live-Demos in einem einzigen docmd-Repository."
layout: article
date: "2026-12-10"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Architektur", "Workspaces", "i18n"]
cover: "/assets/images/blog/multi-repo-workspaces.webp"
backLabel: "Zurück zum Blog"
---

Dokumentation bleibt selten für immer bei einem einzigen Produkt. Sobald du ein CLI, zwei SDKs und begleitende Bibliotheken auslieferst, teilen Teams alles entweder in getrennte Subdomains auf (was Navigation und Suche zerreißt) oder flicken Reverse-Proxy-Regeln über fünf separate CI-Pipelines zusammen. `docmd` bildet den gesamten Multi-Projekt-Hub nativ in einem Repository und einem einzigen `site/`-Build ab.

## Den Root-Workspace strukturieren

`docs.docmd.io` selbst läuft genau nach diesem Muster: Eine zentrale `docmd.config.json` hängt die Hauptdokumentation unter `/` ein, begleitende Bibliotheken unter `/search`, `/assistant`, `/lite-audit` und `/aiplug` sowie Live-Template-Showcases unter `/templates/*`:

```json "docmd.config.json"
{
  "template": "default",
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "title": "docmd", "prefix": "/", "src": "docmd-main" },
        { "title": "docmd search", "prefix": "/search", "src": "docmd-search" }
      ],
      "Libraries": [
        { "title": "lite-audit", "prefix": "/lite-audit", "src": "lite-audit" },
        { "title": "aiplug", "prefix": "/aiplug", "src": "aiplug" }
      ],
      "Templates": [
        { "title": "Default", "prefix": "/templates/default", "src": "templates/default" },
        { "title": "Default: Indigo", "prefix": "/templates/default-indigo", "src": "templates/default-indigo", "hidden": true }
      ]
    }
  }
}
```

Drei kleine Details halten große Workspaces für Lesende angenehm übersichtlich:

- **Gruppierter Projekt-Switcher**: Ordnet zusammengehörige Produkte unter Überschriften (`Core`, `Libraries`, `Templates`) statt in einer flachen Liste.
- **Klare Namen als Standard (`showPath: false`)**: Blendet rohe `/prefix`-Pfade im Dropdown aus, solange du sie nicht gezielt mit `showPath: true` einblendest.
- **Ausgeblendete Unterprojekte (`hidden: true`)**: Ermöglicht Live-Paletten-Demos oder interne Sandboxes, die sauber nach `site/` kompiliert werden, ohne das Switcher-Menü zu überladen.

## Versionen und Sprachen im Hauptprojekt schichten

Unterprojekte erben Root-Standards (`cloud`, `layout.banners`, gemeinsame `assets/`) und ergänzen eigene `versions` und `i18n` in ihrer lokalen `docmd.config.json`:

```json "docmd-main/docmd.config.json"
{
  "versions": {
    "current": "11",
    "position": "sidebar-top",
    "all": [
      { "id": "11", "dir": "v11", "label": "v0.11.0", "tag": "latest" },
      { "id": "10", "dir": "v10", "label": "v0.10.0" }
    ]
  },
  "i18n": {
    "default": "en",
    "position": "sidebar-top",
    "locales": [
      { "id": "en", "label": "English" },
      { "id": "de", "label": "Deutsch" },
      { "id": "es", "label": "Español" },
      { "id": "zh", "label": "中文" }
    ]
  }
}
```

Wenn ein Versions-Dropdown mit einem `tag`-Badge neben einem Sprachumschalter in derselben Seitenleisten-Zeile steht, klappt der Auto-Compact-Switcher von `docmd` die Sprachauswahl bei knapper Breite sauber auf das Übersetzungs-Icon ein und öffnet beim Klick die vollständige Liste.

## Schnelle inkrementelle Builds über 20+ Projekte hinweg

Da das inkrementelle `.docmd/`-Caching standardmäßig aktiv ist, überspringt eine Änderung an einer Seite in `docmd-main` automatisch das Neukompilieren unberührter Bibliotheksprojekte und Template-Demos. Führe nach Umstrukturierungen `npx @docmd/core doctor` aus, um jeden projektübergreifenden Link in einem Durchlauf zu prüfen.

## Weiterführend

- [Multi-Projekt-Workspaces](../configuration/workspaces.md)
- [Versionierung konfigurieren](../configuration/versioning.md)
- [Lokalisierung konfigurieren](../configuration/localisation/index.md)
