---
title: "API Reference Layout"
description: "Expand pages into a wide two-column reference layout for OpenAPI and SDK docs."
---

## Usage

Use `layout: reference` (or alias `layout: api`) to expand a page into a wide two-column reference layout. The right Table of Contents rail is hidden automatically so OpenAPI request builders, schema trees, and side-by-side code samples have full breathing room.

```yaml
---
title: "Users API"
layout: reference
---
```

::: callout tip "Automatic Detection" icon:sparkles
Pages containing a `::: openapi` container or `openapi` fenced block automatically enter `reference` mode unless you explicitly set `layout: doc`.
:::

## Pairing with HTTP Method Navigation Badges

Combine `layout: reference` pages with `badge` entries in `navigation.json` so readers can scan HTTP methods directly from the sidebar:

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

Method names (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS`, `SSE`) receive semantic color coding automatically.

## Combining with Parameter Blocks

Pair `layout: reference` with `::: param` containers and `::: code-group` request snippets when documenting non-OpenAPI SDKs or GraphQL endpoints.
