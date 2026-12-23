---
title: "OpenAPI Plugin"
description: "Static API reference documentation rendered directly from OpenAPI 3.x specifications at build-time."
---

The `@docmd/plugin-openapi` plugin converts OpenAPI 3.x specification files (JSON or YAML) into structured, searchable API reference pages. Following Docmd's zero-JS runtime philosophy, every endpoint, parameter table, and schema model is compiled into static HTML during build processing.

![Static OpenAPI compilation illustration](/assets/images/blog/openapi-generation.webp){.size-large .align-centre}

## Configuration Options

Configure global OpenAPI rendering parameters in `docmd.config.json`:

| Option | Type | Default | Technical Description |
| :--- | :--- | :--- | :--- |
| `info` | `boolean` | `true` | Display API title, version, and description from the specification `info` block. |
| `download` | `boolean` | `false` | Add a direct download link for the raw JSON/YAML specification file. |
| `summaryOnly` | `boolean` | `false` | Render high-level method and path summaries without full parameter schemas. |
| `console` | `boolean` | `true` | Render the sticky multi-language code snippet tabs (`cURL`, `JavaScript`, `Python`, `Go`) and interactive **Live / Mock** API Console panel alongside each endpoint (`tryIt` also accepted as an alias). |
| `allowRawHtml` | `boolean` | `false` | Permit unescaped raw HTML within specification description strings. |

### Global Configuration Example

```json "docmd.config.json"
{
  "plugins": {
    "openapi": {
      "info": true,
      "download": true,
      "summaryOnly": false
    }
  }
}
```

## Usage & Syntax

Embed a full specification or filter to a single endpoint using either the `::: openapi` container or an `openapi` fenced code block:

### Container Syntax (Full Spec or Single Endpoint)

```markdown
<!-- Render full OpenAPI spec -->
::: openapi ./assets/openapi.yaml /:::

<!-- Render one specific endpoint on its own page -->
::: openapi ./assets/openapi.yaml POST /v1/users/{id} /:::
```

### Fenced Code Block Syntax

````markdown
```openapi
assets/openapi.json
```
````

## API Reference Mode and Interactive Console

Any page containing an OpenAPI block automatically enters **API Reference Mode** (or you can enable it manually on custom pages with `layout: reference` in frontmatter). Reference mode hides the narrow right-hand TOC rail and widens the canvas into a 2-column split across Default, Classic, and Summer templates:

- **Left Column**: Method badge, copyable endpoint path, parameter tables, request body schemas, and expandable response models.
- **Right Sticky Column**:
  - **Synced Code Samples**: Auto-generated `cURL`, `JavaScript`, `Python`, and `Go` snippets synced across endpoints via `localStorage`.
  - **Interactive API Console**: Switch between **Mock** mode (synthesising realistic JSON responses directly from your OpenAPI `examples` and `schema` so static sites work offline with zero CORS issues) and **Live** mode (real browser `fetch()` with editable server URL, Bearer token, path/query/header parameters, JSON body, HTTP status badge, and measured latency).

::: callout tip "Conditional Zero-Bloat Asset Loading" icon:zap
OpenAPI stylesheets and the interactive API Console script are injected ONLY on pages that actually render an OpenAPI block. Non-API pages ship zero extra CSS or JavaScript.
:::

### Live Rendered Output

Below is an interactive live rendering of `assets/docmd-api.json`:

```openapi
assets/docmd-api.json
```

### Specification Output

The plugin parses and renders:

* **HTTP Method Badges**: Colour-coded badges (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
* **Endpoint Paths**: Parameterised path strings.
* **Parameter Tables**: Name, position (`path`, `query`, `header`, `cookie`), data type, requirement flag, and descriptions.
* **Request & Response Models**: Structured schema tables containing field types, formats, constraints, and default values.
* **Examples & Payloads**: Multi-format request body and response payload examples (`application/json`, `application/xml`, etc.).
* **Contained Schema Scrolling**: Deeply nested schema models scroll cleanly within their `.oa-table-wrap` container without causing horizontal viewport blowouts.
* **Deprecation Banners**: Inline warnings for endpoints flagged with `deprecated: true`.

::: callout tip "Zero-JS Build-Time Execution" icon:zap
All OpenAPI specs are parsed into static HTML during compilation. No heavy client-side JavaScript libraries are loaded at runtime, keeping page load times minimal and ensuring full search indexability.
:::

## Technical Compatibility

| Specification Feature | Compatibility Level |
| :--- | :--- |
| OpenAPI 3.x (JSON) | Native support |
| OpenAPI 3.x (YAML) | Supported (`js-yaml` dependency) |
| Swagger 2.0 | Legacy (Convert to OpenAPI 3.x prior to build) |
| Request & Response Examples | Full support (single & multi-example maps) |
| Internal `$ref` Schemas | Full resolution |
| Polymorphic `oneOf` / `anyOf` | Rendered as union types |
| Deprecated Operations | Supported inline |