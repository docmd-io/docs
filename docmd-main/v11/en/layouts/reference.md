---
title: "Reference Layout"
description: "Expand documentation pages into a wide two-column canvas for OpenAPI interactive consoles, SDK methods, and parameter tables."
type: guide
---

Set `layout: reference` (or alias `layout: api` / `layout: api-reference`) to widen the content canvas and hide the narrow right-hand Table of Contents rail. This gives OpenAPI request builders, schema trees, and side-by-side code blocks full horizontal room.

## Enabling reference layout

```yaml
---
title: "Users API"
description: "Create, retrieve, update, and delete user accounts."
layout: reference
---
```

::: callout tip "Automatic detection for OpenAPI" icon:sparkles
Any page containing a `::: openapi` container or an `openapi` fenced code block activates `layout: reference` automatically unless you explicitly set `layout: doc`.
:::

## HTTP method navigation badges

Pair `layout: reference` pages with `badge` labels in `navigation.json` so readers can scan endpoints straight from the sidebar:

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

Method labels (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS`, `SSE`) receive semantic colour coding automatically across all templates.

## Composing manual SDK and GraphQL references

When documenting SDK methods or GraphQL operations without an OpenAPI file, combine `layout: reference` with `::: param` blocks and synced `::: code-group` request snippets:

```markdown
::: param limit integer optional default:"20" in:"query"
Maximum number of records returned per page (`1` to `100`).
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

## Related

::: grids
    ::: grid
        ::: tile "OpenAPI Plugin" url:"../plugins/openapi.md" icon:"webhook" description:"Render OpenAPI 3.x specs with an interactive Try It console." /:::
    :::
    ::: grid
        ::: tile "Parameters & Fields" url:"../content/containers/param.md" icon:"list-tree" description:"Document request parameters and response payloads cleanly." /:::
    :::
    ::: grid
        ::: tile "Code Groups" url:"../content/containers/code-group.md" icon:"folder-code" description:"Create synced multi-language request examples." /:::
    :::
:::
