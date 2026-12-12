---
title: "Parameters & Fields"
description: "Document API parameters, configuration options, CLI flags, and response payloads with structured param containers in docmd."
---

The `param` container (along with aliases `field` and `response-field`) renders structured property definitions for API endpoints, SDK options, CLI flags, and configuration schemas. It supports rich Markdown descriptions and arbitrary nesting for child object fields.

## Container Syntax

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
Project authentication token passed via `Authorization: Bearer`.
:::
```

Positional shorthand is also supported:

```markdown
::: param timeoutMs number optional default="5000"
Request timeout in milliseconds.
:::
```

## Supported Attributes

| Attribute | Description |
| :--- | :--- |
| `name` | Property identifier displayed in bold monospace (1st positional argument). |
| `type` | Data type pill such as `string`, `number`, `boolean`, `object`, or `string[]` (2nd positional argument). |
| `in` | Optional parameter location tag (`path`, `query`, `header`, `body`, `cookie`). |
| `required` / `optional` / `deprecated` | Status flags displayed as semantic badges. |
| `default` | Default value rendered as a muted pill. |
| Aliases | `::: field` and `::: response-field` share the exact same attribute syntax. |

## Live Example (With Nested Child Fields)

::: param name="apiKey" type="string" required in="header" default="env.DOCMD_KEY"
Your project API key. Pass it in the `Authorization: Bearer` header.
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

::: response-field name="status" type="string"
Returns `"ok"` once the job has been accepted.
:::
