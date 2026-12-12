---
title: "Tarjetas de Vista Previa (Tile)"
description: "Crea tarjetas enlazadas con iconos, imágenes de portada, insignias y alturas equilibradas en cuadrículas en docmd."
---

El contenedor `tile` (alias `preview-tile`) genera tarjetas clicables con icono Lucide o imagen de portada 16:9, insignia opcional, descripción en Markdown y enlace inferior alineado. Se expanden al ancho completo de forma individual o se igualan en altura dentro de `::: grids`.

## Sintaxis

```markdown
::: tile "Inicio Rápido" url:"/getting-started/quick-start" icon:"rocket" badge:"Guía" cta:"Leer guía"
Instala docmd y publica tu primer sitio en menos de 30 segundos.
:::
```

## Atributos soportados

| Atributo | Descripción |
| :--- | :--- |
| `title` | Título de la tarjeta (1.er argumento posicional). |
| `url` / `href` / `link` | URL de destino (2.º argumento posicional). |
| `icon` | Icono Lucide opcional con fondo de acento. |
| `image` / `img` / `cover` | Imagen superior 16:9 opcional. |
| `badge` / `tag` | Insignia de estado en la esquina superior derecha. |
| `cta` | Texto inferior del enlace (`Explore` u `Open` por defecto). |

## Ejemplo en vivo

::: grids
::: grid
::: tile "Grupos de Código" url:"/content/containers/code-group" icon:"code-2" badge:"Nuevo"
Pestañas de código sincronizadas entre páginas para cualquier lenguaje.
:::
:::
::: grid
::: tile "Referencia OpenAPI" url:"/plugins/openapi" icon:"terminal" badge:"Interactivo"
Documentación en dos columnas con ejemplos sincronizados y Try It en modo Live o Mock.
:::
:::
:::
