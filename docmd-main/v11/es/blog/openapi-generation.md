---
title: "Cómo crear una referencia interactiva de API a partir de una especificación OpenAPI"
description: "Combina layout: reference, ::: openapi, grupos de código sincronizados e insignias de método HTTP en la barra lateral para publicar un portal de API rápido en dos columnas con consolas Mock y Live."
layout: article
date: "2026-12-15"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["API", "OpenAPI"]
cover: "/assets/images/blog/openapi-generation.webp"
backLabel: "Volver al blog"
---

La mayoría de los equipos de documentación mantienen las guías narrativas en un repositorio y delegan la referencia de API a un portal externo de Swagger o Redoc, obligando a los lectores a saltar entre dos diseños y dos buscadores distintos. En `docmd`, tu especificación OpenAPI 3.x se compila a HTML estático junto a tus guías, con un lienzo de dos columnas y una **consola interactiva de API (Mock / Live)**.

## Cómo incrustar una especificación completa o un endpoint por página

Coloca tu archivo OpenAPI en YAML o JSON dentro de `assets/` y renderiza la especificación entera o cada operación en su propia página:

```markdown "docs/api/create-project.md"
---
title: "Create Project"
description: "Register a new documentation project and receive a projectId."
layout: reference
---

::: openapi ../../assets/openapi.yaml POST /v1/projects /:::
```

Cualquier página que contenga `::: openapi` activa automáticamente `layout: reference`, ocultando la barra derecha del índice de contenidos para que los esquemas de parámetros queden despejados a la izquierda mientras los ejemplos sincronizados en `cURL`, `JavaScript`, `Python` y `Go` permanecen fijos a la derecha.

## Insignias de métodos HTTP con código de colores en la barra lateral

Facilita la lectura rápida del árbol de endpoints añadiendo entradas `badge` en `navigation.json`:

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

Las insignias `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `WS` y `SSE` reciben estilos monoespaciados con colores semánticos automáticamente en las plantillas Default, Classic y Summer.

## Modo Mock frente a modo Live en la consola de API

La consola fija de la derecha funciona en dos modos:

- **Modo Mock**: sintetiza respuestas JSON realistas directamente a partir de las definiciones `examples` y `schema` de tu archivo OpenAPI. Los lectores pueden probar solicitudes incluso en sitios 100 % estáticos, sin configurar CORS ni autenticación.
- **Modo Live**: ejecuta llamadas reales con `fetch()` desde el navegador, con URL de servidor editable, tokens Bearer, parámetros de ruta/consulta/cabecera e indicadores medidos de estado HTTP y latencia.

Como `@docmd/plugin-openapi` inyecta su hoja de estilos y el script de la consola de forma condicional, las páginas de guías que no son de API no pagan ningún coste extra en CSS ni JavaScript.

## Lecturas adicionales

- [Referencia del plugin OpenAPI](../plugins/openapi.md)
- [Diseño de referencia de API](../layouts/reference.md)
- [Contenedor de parámetros y campos](../content/containers/param.md)
