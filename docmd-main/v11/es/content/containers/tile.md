---
title: "Tarjetas de Vista Previa"
description: "Crea tarjetas de navegación enlazadas con iconos, imágenes de portada, insignias y cuadrículas equilibradas en docmd."
---

El contenedor `tile` (alias `preview-tile`) genera tarjetas completamente clicables con icono Lucide o banner 16:9, insignia opcional, descripción en Markdown y pie alineado al fondo. Ocupan todo el ancho de forma independiente o se equilibran en altura dentro de `::: grids`.

## Atributos Compatibles

| Atributo | Por defecto | Descripción |
| :--- | :--- | :--- |
| `title` | 1.º posicional | Encabezado de la tarjeta. |
| `url` / `href` / `link` | 2.º posicional | URL de destino (omite para tarjeta estática; enlaces externos abren en nueva pestaña con `↗`). |
| `icon` | Ninguno | Icono Lucide en una insignia con tinte de acento. |
| `image` / `img` / `cover` | Ninguno | Imagen de portada en un banner superior 16:9. |
| `badge` / `tag` | Ninguno | Píldora de estado opcional arriba a la derecha. |
| `cta` | `Explore` / `Open` | Texto personalizado del pie de acción. |

## Ejemplos en Vivo

### Cuadrícula Equilibrada de Tarjetas con Iconos

::: grids
::: grid
::: tile "Grupos de Código" url:"/es/content/containers/code-group" icon:"code-2" badge:"Nuevo"
Pestañas de código sincronizadas entre páginas sin depender de un solo ecosistema.
:::
:::
::: grid
::: tile "Referencia OpenAPI" url:"/es/plugins/openapi" icon:"terminal" badge:"Interactivo" cta:"Explorar OpenAPI"
Documentación en dos columnas con ejemplos sincronizados y cliente Try It en vivo o simulado.
:::
:::
:::

### Banner con Imagen de Portada y Enlace Externo

::: grids
::: grid
::: tile "Vista Previa de Documentación" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"Plantilla" cta:"Ver plantilla"
Espaciado editorial limpio, paletas en vivo y navegación sin configuración.
:::
:::
::: grid
::: tile "docmd en GitHub" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"Código Abierto" cta:"Ver repositorio"
Explora el código fuente del monorepo, notas de versión y plugins en GitHub.
:::
:::
:::

### Tarjeta de Ancho Completo y Tarjeta Estática

::: tile "Árbol de Archivos y Visor Diff" url:"/es/content/containers/diff" icon:"git-compare" cta:"Comparar diffs"
Las tarjetas independientes se expanden limpiamente al ancho de la columna principal.
:::

::: tile "Tarjeta Estática (Sin Enlace)" icon:"layers" badge:"Info"
Omite `url` cuando quieras destacar una capacidad sin enlazar a otra página.
:::
