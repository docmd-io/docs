---
title: "Blogs y artículos"
description: "Incrusta cuadrículas de artículos dinámicas, filtrables y paginadas o listas editoriales en cualquier página con ::: blogs."
---

El contenedor `::: blogs` (alias `::: articles`) recopila artículos de todo tu sitio en tiempo de compilación y los muestra como una cuadrícula adaptable de tarjetas de vista previa o una lista editorial limpia, con filtrado interactivo por etiquetas en el cliente y paginación.

## Uso rápido

```markdown
::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## Vista previa en cuadrícula

Aquí tienes un contenedor `::: blogs` en vivo que toma los artículos directamente desde `/blog/` en este mismo sitio de documentación:

::: blogs view:grid limit:4 cols:2 filter:true /:::

## Vista previa en lista

Cambia a `view:list` para mostrar listas compactas de tipo historial o archivo editorial, filtradas de forma opcional por etiquetas concretas:

```markdown
::: blogs view:list limit:3 tags:"IA" filter:false /:::
```

::: blogs view:list limit:3 tags:"IA" filter:false /:::

## Opciones de configuración

| Atributo | Valores | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `view` | `grid` \| `list` | `grid` | Renderiza tarjetas de vista previa (`grid`) o filas editoriales limpias (`list`). |
| `cols` | `2` \| `3` | `2` | Número de columnas en modo `grid` (se adapta en pantallas pequeñas). |
| `limit` | `number` | `6` | Artículos mostrados por página (`0` desactiva la paginación y muestra todos). |
| `filter` | `true` \| `false` | `true` | Muestra chips interactivos de filtro por etiquetas encima de la colección cuando hay 2 o más etiquetas. |
| `tags` | `"IA,Lanzamiento"` | *(todas)* | Pre-filtra la colección para mostrar solo artículos que coincidan con alguna de las etiquetas indicadas. |
| `dir` | `"/blog"` | *(todos)* | Restringe los artículos incluidos a un prefijo de directorio específico. |
| `sort` | `newest` \| `oldest` \| `title` | `newest` | Controla el orden usando `date` o `title` del frontmatter. |
| `show` | `"image,date,author,tags,excerpt,readingTime"` | *(todos)* | Elige explícitamente qué campos de metadatos aparecen en las tarjetas. |
| `hide` | `"image,author"` | *(ninguno)* | Oculta campos concretos sin tener que reescribir toda la lista `show`. |
| `featured` | `true` \| `false` | `false` | Muestra únicamente artículos con `featured: true` en el frontmatter. |
| `empty` | `"Aún no hay publicaciones."` | *(por defecto)* | Mensaje personalizado cuando no coincide ningún artículo. |

::: callout tip "¿Qué páginas se recopilan?" icon:sparkles
`::: blogs` recopila automáticamente cualquier página que no sea borrador con `layout: article` (o `layout: blog`) o ubicada dentro de `/blog/` o `/articles/`. Usa `draft: true` o `listed: false` en el frontmatter para excluir una página.
:::
