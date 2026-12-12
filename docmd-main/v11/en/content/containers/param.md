---
title: "Parameters & Fields"
description: "Document API parameters, configuration options, CLI flags, and response payloads with structured param containers in docmd."
---

The `param` container (along with aliases `field` and `response-field`) renders structured property definitions for API endpoints, SDK options, CLI flags, and configuration schemas. It supports rich Markdown descriptions, status pills, and arbitrary nesting for child object properties.

::: callout info "Param vs. OpenAPI Plugin" icon:info
Use `::: param` when documenting individual CLI flags, SDK options, or handwritten endpoint schemas directly in Markdown. If you already maintain an OpenAPI 3.x or Swagger spec file, use the [OpenAPI Plugin](/plugins/openapi) (`::: openapi ./spec.yaml /:::`) to generate full endpoint docs and an interactive API Console automatically.
:::

## Container Syntax

### Named Attributes

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
Project authentication token passed via `Authorization: Bearer`.
:::
```

### Positional Shorthand

```markdown
::: param timeoutMs number optional default="5000"
Request timeout in milliseconds.
:::
```

## Options & Attributes

| Attribute / Alias | Default | Description |
| :--- | :--- | :--- |
| `name` | 1st positional | Property identifier rendered in bold monospace. |
| `type` | 2nd positional | Type pill such as `string`, `number`, `boolean`, `object`, or `string[]`. |
| `in` | None | Optional request location tag (`path`, `query`, `header`, `body`, `cookie`). |
| `required` | Off | Displays a red **required** status badge. |
| `optional` | Off | Displays a muted **optional** status badge. |
| `deprecated` | Off | Displays an amber **deprecated** warning badge. |
| `default` | None | Default value rendered in a muted pill (e.g. `default="5000"`). |
| `::: field` / `::: response-field` | Aliases | Identical syntax for documenting config fields and JSON response payloads. |

## Live Examples

### Request Parameters (Headers, Query, Nested Objects, Deprecated)

::: param name="Authorization" type="string" required in="header"
Bearer API token formatted as `Bearer <token>`.
:::

::: param limit number optional in="query" default="25"
Maximum number of records returned per page (`1` to `100`).
:::

::: param name="options" type="object" optional
Optional request behavior overrides.

::: param name="timeoutMs" type="number" optional default="5000"
Maximum duration to wait before aborting the request.
:::

::: param name="retries" type="integer" optional default="2"
Number of automatic retries on `5xx` responses.
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
Retained for backwards compatibility with v0.9 clients. Migrate to `options.mode`.
:::

### Response Fields (`::: response-field` & `::: field`)

::: response-field name="status" type="string"
Returns `"ok"` once the job has been accepted.
:::

::: field name="jobId" type="string"
Unique UUID you can pass to `GET /jobs/{jobId}` to inspect build progress.
:::
