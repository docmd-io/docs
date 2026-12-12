---
title: "Parámetros y Campos"
description: "Documenta parámetros de API, opciones de configuración, banderas CLI y campos de respuesta con contenedores param."
---

El contenedor `param` (junto con los alias `field` y `response-field`) renderiza definiciones estructuradas de propiedades con insignias de tipo, estado, ubicación y anidación arbitraria para objetos hijos.

::: callout info "Param vs. Plugin OpenAPI" icon:info
Usa `::: param` para documentar manualmente opciones de SDK, banderas CLI o campos de configuración en Markdown. Si ya tienes un archivo OpenAPI 3.x o Swagger, usa el [Plugin OpenAPI](/es/plugins/openapi) (`::: openapi ./spec.yaml /:::`) para generar automáticamente endpoints completos y una Consola API interactiva.
:::

## Atributos Compatibles

| Atributo / Alias | Por defecto | Descripción |
| :--- | :--- | :--- |
| `name` | 1.º posicional | Identificador en monoespaciado en negrita. |
| `type` | 2.º posicional | Insignia de tipo (`string`, `number`, `boolean`, `object`, `string[]`). |
| `in` | Ninguno | Ubicación opcional (`path`, `query`, `header`, `body`, `cookie`). |
| `required` / `optional` / `deprecated` | Desactivado | Insignias semánticas de estado. |
| `default` | Ninguno | Valor predeterminado en una píldora tenue. |
| `::: field` / `::: response-field` | Alias | Sintaxis idéntica para campos de configuración y respuestas JSON. |

## Ejemplos en Vivo

### Parámetros de Solicitud (Encabezados, Consulta, Anidados, Obsoletos)

::: param name="Authorization" type="string" required in="header"
Token Bearer en el formato `Bearer <token>`.
:::

::: param limit number optional in="query" default="25"
Número máximo de registros por página (`1` a `100`).
:::

::: param name="options" type="object" optional
Sobrescrituras opcionales del comportamiento de la solicitud.

::: param name="timeoutMs" type="number" optional default="5000"
Tiempo máximo de espera antes de cancelar la solicitud.
:::

::: param name="retries" type="integer" optional default="2"
Número de reintentos automáticos ante respuestas `5xx`.
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
Conservado por compatibilidad con clientes v0.9. Migra a `options.mode`.
:::

### Campos de Respuesta (`::: response-field` y `::: field`)

::: response-field name="status" type="string"
Devuelve `"ok"` cuando el trabajo ha sido aceptado.
:::

::: field name="jobId" type="string"
UUID único para consultar el progreso mediante `GET /jobs/{jobId}`.
:::
