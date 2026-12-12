---
title: "Parámetros y Campos"
description: "Documenta parámetros de API, opciones de configuración, flags CLI y campos de respuesta de forma estructurada en docmd."
---

El contenedor `param` (junto con los alias `field` y `response-field`) renderiza definiciones estructuradas de propiedades para endpoints de API, SDKs, CLI y configuración, incluyendo campos anidados.

## Sintaxis

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
Token de autenticación enviado en la cabecera `Authorization: Bearer`.
:::
```

## Atributos soportados

| Atributo | Descripción |
| :--- | :--- |
| `name` | Nombre de la propiedad en fuente monoespaciada (1.er argumento posicional). |
| `type` | Etiqueta de tipo como `string`, `number`, `boolean`, `object` (2.º argumento posicional). |
| `in` | Ubicación opcional (`path`, `query`, `header`, `body`, `cookie`). |
| `required` / `optional` / `deprecated` | Insignias semánticas de estado. |
| `default` | Valor por defecto mostrado como píldora. |
| Alias | `::: field` y `::: response-field`. |

## Ejemplo en vivo

::: param name="apiKey" type="string" required in="header" default="env.DOCMD_KEY"
Clave API del proyecto enviada en la cabecera `Authorization: Bearer`.
:::

::: param name="options" type="object" optional
Opciones adicionales de la solicitud.

::: param name="timeoutMs" type="number" optional default="5000"
Tiempo máximo de espera en milisegundos.
:::
:::
