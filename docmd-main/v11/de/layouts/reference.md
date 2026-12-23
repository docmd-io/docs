---
title: "Referenz-Layout"
description: "Erweitere Dokumentationsseiten auf ein breites Zweispalt-Layout für interaktive OpenAPI-Konsolen, SDK-Methoden und Parametertabellen."
type: guide
---

Mit `layout: reference` (oder den Aliasen `layout: api` / `layout: api-reference`) verbreiterst du den Inhaltsbereich und blendest das schmale rechte Inhaltsverzeichnis aus. So bekommen OpenAPI-Request-Builder, Schema-Bäume und nebeneinanderliegende Codeblöcke volle horizontale Breite.

## Referenz-Layout aktivieren

```yaml
---
title: "Users API"
description: "Benutzerkonten anlegen, abrufen, aktualisieren und löschen."
layout: reference
---
```

::: callout tip "Automatische Erkennung für OpenAPI" icon:sparkles
Jede Seite mit einem `::: openapi`-Container oder einem `openapi`-Codeblock aktiviert automatisch `layout: reference`, sofern du nicht ausdrücklich `layout: doc` festlegst.
:::

## HTTP-Methoden-Badges in der Navigation

Kombiniere `layout: reference`-Seiten mit `badge`-Labels in `navigation.json`, damit Leser Endpunkte direkt in der Sidebar erfassen können:

```json "navigation.json"
{
  "title": "Users API",
  "children": [
    { "title": "List Users", "path": "/api/list-users", "badge": "GET" },
    { "title": "Create User", "path": "/api/create-user", "badge": "POST" },
    { "title": "Update User", "path": "/api/update-user", "badge": "PATCH" },
    { "title": "Delete User", "path": "/api/delete-user", "badge": "DELETE" }
  ]
}
```

Methoden-Labels (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS`, `SSE`) erhalten in allen Templates automatisch eine semantische Farbcodierung.

## Manuelle SDK- und GraphQL-Referenzen aufbauen

Wenn du SDK-Methoden oder GraphQL-Operationen ohne OpenAPI-Datei dokumentierst, kombiniere `layout: reference` mit `::: param`-Blöcken und synchronisierten `::: code-group`-Request-Beispielen:

```markdown
::: param limit integer optional default:"20" in:"query"
Maximale Anzahl der Datensätze pro Seite (`1` bis `100`).
:::

::: code-group
```bash [cURL]
curl https://api.example.com/v1/users?limit=20
```
```typescript [TypeScript]
const users = await client.users.list({ limit: 20 });
```
:::
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "OpenAPI-Plugin" url:"../plugins/openapi.md" icon:"webhook" description:"OpenAPI-3.x-Spezifikationen mit interaktiver Try-It-Konsole darstellen." /:::
    :::
    ::: grid
        ::: tile "Parameter & Felder" url:"../content/containers/param.md" icon:"list-tree" description:"Request-Parameter und Response-Payloads übersichtlich dokumentieren." /:::
    :::
    ::: grid
        ::: tile "Code-Gruppen" url:"../content/containers/code-group.md" icon:"folder-code" description:"Synchronisierte mehrsprachige Request-Beispiele erstellen." /:::
    :::
:::
