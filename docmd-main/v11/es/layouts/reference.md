---
title: "Diseño de referencia"
description: "Expande las páginas de documentación a un lienzo amplio de dos columnas para consolas interactivas OpenAPI, métodos de SDK y tablas de parámetros."
type: guide
---

Establece `layout: reference` (o los alias `layout: api` / `layout: api-reference`) para ensanchar el lienzo de contenido y ocultar el carril derecho de la tabla de contenidos. Así, los constructores de peticiones OpenAPI, los árboles de esquemas y los bloques de código en paralelo disponen de todo el espacio horizontal.

## Activar el diseño de referencia

```yaml
---
title: "API de usuarios"
description: "Crea, consulta, actualiza y elimina cuentas de usuario."
layout: reference
---
```

::: callout tip "Detección automática para OpenAPI" icon:sparkles
Cualquier página que incluya un contenedor `::: openapi` o un bloque de código cercado `openapi` activa `layout: reference` automáticamente, salvo que definas de forma explícita `layout: doc`.
:::

## Insignias de método HTTP en la navegación

Combina las páginas con `layout: reference` con etiquetas `badge` en `navigation.json` para que quienes leen puedan identificar endpoints directamente desde la barra lateral:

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

Las etiquetas de método (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS`, `SSE`) reciben colores semánticos de manera automática en todas las plantillas.

## Componer referencias manuales de SDK y GraphQL

Al documentar métodos de SDK u operaciones GraphQL sin un archivo OpenAPI, combina `layout: reference` con bloques `::: param` y fragmentos de petición sincronizados mediante `::: code-group`:

```markdown
::: param limit integer optional default:"20" in:"query"
Número máximo de registros devueltos por página (de `1` a `100`).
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

## Relacionado

::: grids
    ::: grid
        ::: tile "Plugin OpenAPI" url:"../plugins/openapi.md" icon:"webhook" description:"Renderiza especificaciones OpenAPI 3.x con una consola interactiva Try It." /:::
    :::
    ::: grid
        ::: tile "Parámetros y campos" url:"../content/containers/param.md" icon:"list-tree" description:"Documenta parámetros de petición y respuestas con claridad." /:::
    :::
    ::: grid
        ::: tile "Grupos de código" url:"../content/containers/code-group.md" icon:"folder-code" description:"Crea ejemplos de peticiones sincronizados en varios lenguajes." /:::
    :::
:::
