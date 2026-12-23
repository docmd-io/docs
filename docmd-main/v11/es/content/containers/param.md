---
title: "Parámetros y campos"
description: "Documenta parámetros de API, opciones de configuración, indicadores CLI y respuestas con contenedores estructurados param en docmd."
---

El contenedor `param` (junto con sus alias `field` y `response-field`) renderiza definiciones estructuradas de propiedades para endpoints de API, opciones de SDK, indicadores CLI y esquemas de configuración. Admite descripciones en Markdown enriquecido, etiquetas de estado y anidamiento arbitrario para propiedades hijas de objetos.

::: callout info "Param frente al complemento OpenAPI" icon:info
Usa `::: param` cuando documentes indicadores CLI individuales, opciones de SDK o esquemas de endpoints escritos manualmente en Markdown. Si ya mantienes un archivo de especificación OpenAPI 3.x o Swagger, usa el [complemento OpenAPI](/plugins/openapi) (`::: openapi ./spec.yaml /:::`) para generar automáticamente la documentación completa de endpoints y una consola interactiva de API.
:::

## Sintaxis del contenedor

### Atributos con nombre

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
Token de autenticación del proyecto enviado mediante `Authorization: Bearer`.
:::
```

### Forma abreviada posicional

```markdown
::: param timeoutMs number optional default="5000"
Tiempo de espera máximo de la solicitud en milisegundos.
:::
```

## Opciones y atributos

| Atributo / Alias | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `name` | 1.er argumento posicional | Identificador de la propiedad mostrado en negrita monoespaciada. |
| `type` | 2.o argumento posicional | Etiqueta de tipo como `string`, `number`, `boolean`, `object` o `string[]`. |
| `in` | Ninguno | Etiqueta opcional de ubicación en la solicitud (`path`, `query`, `header`, `body`, `cookie`). |
| `required` | Desactivado | Muestra una insignia roja de estado **required**. |
| `optional` | Desactivado | Muestra una insignia discreta de estado **optional**. |
| `deprecated` | Desactivado | Muestra una insignia de advertencia ámbar **deprecated**. |
| `default` | Ninguno | Valor por defecto mostrado en una etiqueta discreta (por ejemplo, `default="5000"`). |
| `::: field` / `::: response-field` | Alias | Sintaxis idéntica para documentar campos de configuración y cargas útiles de respuesta JSON. |

## Ejemplos en vivo

### Parámetros de solicitud (encabezados, consulta, objetos anidados y obsoletos)

::: param name="Authorization" type="string" required in="header"
Token de API Bearer con el formato `Bearer <token>`.
:::

::: param limit number optional in="query" default="25"
Número máximo de registros devueltos por página (de `1` a `100`).
:::

::: param name="options" type="object" optional
Ajustes opcionales de comportamiento para la solicitud.

::: param name="timeoutMs" type="number" optional default="5000"
Duración máxima de espera antes de cancelar la solicitud.
:::

::: param name="retries" type="integer" optional default="2"
Número de reintentos automáticos ante respuestas `5xx`.
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
Se mantiene por compatibilidad retroactiva con clientes v0.9. Migra a `options.mode`.
:::

### Campos de respuesta y alias

::: response-field name="status" type="string"
Devuelve `"ok"` una vez aceptado el trabajo.
:::

::: field name="jobId" type="string"
UUID único que puedes pasar a `GET /jobs/{jobId}` para consultar el progreso de la compilación.
:::
