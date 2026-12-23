---
title: "Eine interaktive API-Referenz aus einer OpenAPI-Spezifikation erstellen"
description: "Kombiniere layout: reference, ::: openapi, synchronisierte Code-Gruppen und HTTP-Methoden-Badges in der Seitenleiste für ein schnelles zweispaltiges API-Portal mit Mock- und Live-Konsole."
layout: article
date: "2026-12-15"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["API", "OpenAPI"]
cover: "/assets/images/blog/openapi-generation.webp"
backLabel: "Zurück zum Blog"
---

Die meisten Dokumentationsteams pflegen Anleitungen in einem Repository und lagern API-Referenzen in ein separates gehostetes Swagger- oder Redoc-Portal aus. Lesende müssen dadurch zwischen zwei Designs und zwei Suchleisten hin- und herspringen. In `docmd` kompiliert deine OpenAPI-3.x-Spezifikation direkt neben deinen Anleitungen zu statischem HTML mit zweispaltigem Layout und interaktiver **Mock- / Live-API-Konsole**.

## Eine vollständige Spezifikation oder einzelne Endpunkte einbetten

Lege deine OpenAPI-YAML- oder JSON-Datei in `assets/` ab und rendere entweder die gesamte Spezifikation oder einzelne Operationen auf eigenen Seiten:

```markdown "docs/api/create-project.md"
---
title: "Create Project"
description: "Register a new documentation project and receive a projectId."
layout: reference
---

::: openapi ../../assets/openapi.yaml POST /v1/projects /:::
```

Jede Seite mit `::: openapi` aktiviert automatisch `layout: reference` und blendet die schmale rechte Inhaltsverzeichnis-Spalte aus, sodass Parameter-Schemas sauber links stehen, während synchronisierte Anfragebeispiele für `cURL`, `JavaScript`, `Python` und `Go` rechts fixiert bleiben.

## Farbcodierte HTTP-Methoden-Badges in der Seitenleiste

Ermögliche Lesenden schnelles visuelles Scannen im Endpunkt-Baum, indem du `badge`-Einträge in `navigation.json` ergänzt:

```json "navigation.json"
{
  "title": "Projects API",
  "collapsible": true,
  "children": [
    { "title": "List Projects", "path": "/api/list-projects", "badge": "GET" },
    { "title": "Create Project", "path": "/api/create-project", "badge": "POST" },
    { "title": "Update Project", "path": "/api/update-project", "badge": "PATCH" },
    { "title": "Delete Project", "path": "/api/delete-project", "badge": "DELETE" }
  ]
}
```

Badges für `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS` und `SSE` erhalten in den Templates Default, Classic und Summer automatisch semantische Monospace-Farbstile.

## Mock-Modus vs. Live-Modus in der API-Konsole

Die fixierte API-Konsole auf der rechten Seite arbeitet in zwei Modi:

- **Mock-Modus**: Erzeugt realistische JSON-Antworten direkt aus deinen OpenAPI-`examples` und `schema`-Definitionen. Lesende können Anfragen selbst auf 100 % statischen Websites ganz ohne CORS- oder Authentifizierungs-Setup testen.
- **Live-Modus**: Führt echte `fetch()`-Aufrufe im Browser aus, inklusive editierbarer Server-URLs, Bearer-Tokens, Pfad-, Query- und Header-Parametern sowie gemessener HTTP-Status- und Latenzanzeige.

Da `@docmd/plugin-openapi` sein Stylesheet und Konsolen-Skript nur bei Bedarf einbindet, verursachen normale Anleitungsseiten ohne API-Blöcke null zusätzliches CSS oder JavaScript.

## Weiterführend

- [Referenz zum OpenAPI-Plugin](../plugins/openapi.md)
- [API-Referenz-Layout](../layouts/reference.md)
- [Container für Parameter & Felder](../content/containers/param.md)
