---
title: "Building an interactive API reference from an OpenAPI spec"
description: "Pair layout: reference, ::: openapi, synced code groups, and HTTP method sidebar badges to publish a fast two-column API portal with Mock and Live consoles."
layout: article
date: "2026-12-15"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["API", "OpenAPI"]
cover: "/assets/images/blog/openapi-generation.webp"
backLabel: "Back to Blog"
---

Most documentation teams keep narrative guides in one repository and outsource API references to a separate hosted Swagger or Redoc portal, leaving readers jumping between two designs and two search bars. In `docmd`, your OpenAPI 3.x spec compiles into static HTML right alongside your guides with a two-column canvas and an interactive **Mock / Live API Console**.

## Embedding a full spec or one endpoint per page

Drop your OpenAPI YAML or JSON file inside `assets/` and render either the entire specification or individual operations on dedicated pages:

```markdown "docs/api/create-project.md"
---
title: "Create Project"
description: "Register a new documentation project and receive a projectId."
layout: reference
---

::: openapi ../../assets/openapi.yaml POST /v1/projects /:::
```

Any page containing `::: openapi` automatically activates `layout: reference`, hiding the narrow right Table of Contents rail so parameter schemas sit cleanly on the left while synced `cURL`, `JavaScript`, `Python`, and `Go` request samples stay sticky on the right.

## Adding colour-coded HTTP method badges in the sidebar

Give readers instant visual scanning across your endpoint tree by adding `badge` entries in `navigation.json`:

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

`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS`, and `SSE` badges receive semantic monospace colour styling across Default, Classic, and Summer templates automatically.

## Mock mode vs Live mode in the API Console

The sticky right-hand API Console works in two modes:

- **Mock mode**: Synthesises realistic JSON responses straight from your OpenAPI `examples` and `schema` definitions. Readers can test requests even on 100% static sites with zero CORS or authentication setup.
- **Live mode**: Issues real browser `fetch()` calls with editable server URLs, Bearer tokens, path/query/header parameters, and measured HTTP status and latency readouts.

Because `@docmd/plugin-openapi` injects its stylesheet and console script conditionally, non-API guide pages pay zero extra CSS or JavaScript cost.

## Further reading

- [OpenAPI Plugin Reference](../plugins/openapi.md)
- [API Reference Layout](../layouts/reference.md)
- [Parameters & Fields Container](../content/containers/param.md)
