---
title: "Mosaicos de vista previa"
description: "Crea tarjetas de vista previa enlazadas con iconos, imágenes de portada, insignias y cuadrículas equilibradas en docmd."
---

El contenedor `tile` (alias `preview-tile`) crea vistas previas de navegación clicables en toda la tarjeta con una insignia de icono Lucide o un banner de portada 16:9, una insignia de estado opcional, descripción en Markdown y un pie de acción alineado en la parte inferior. Los mosaicos ocupan todo el ancho cuando se usan de forma independiente y se ajustan automáticamente a la misma altura dentro de `::: grids`.

## Sintaxis del contenedor

### Mosaico con icono

```markdown
::: tile "Primeros pasos" url:"/getting-started/quick-start" icon:"rocket" badge:"Guía" cta:"Leer guía"
Instala docmd y compila tu primer sitio en menos de 30 segundos.
:::
```

### Mosaico con imagen de portada

```markdown
::: tile "Plantilla Default" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"v0.11"
Diseño editorial sin bordes con paletas dinámicas y asistente de IA integrado.
:::
```

## Opciones y atributos

| Atributo | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `title` | 1.er argumento posicional | Encabezado del mosaico mostrado en negrita. |
| `url` / `href` / `link` | 2.o argumento posicional | URL de destino. Omítelo para mostrar una tarjeta estática sin enlace. Las URL externas `https://` se abren en una nueva pestaña con una flecha externa (`↗`). |
| `icon` | Ninguno | Nombre de icono de Lucide mostrado dentro de una insignia con el color de acento. |
| `image` / `img` / `cover` | Ninguno | URL de imagen de portada mostrada en un banner superior 16:9 (`http(s):` o relativa a la raíz `/...`). |
| `badge` / `tag` | Ninguno | Insignia opcional en forma de píldora alineada arriba a la derecha del encabezado. |
| `cta` | `Explore` / `Open` | Etiqueta personalizada del enlace inferior que acompaña a la flecha. |

## Ejemplos en vivo

### Cuadrícula de mosaicos con icono de igual altura

::: grids
::: grid
::: tile "Grupos de código sincronizados" url:"/content/containers/code-group" icon:"code-2" badge:"Nuevo"
Bloques de código en pestañas independientes del lenguaje que recuerdan las preferencias del lector entre páginas.
:::
:::
::: grid
::: tile "Referencia OpenAPI" url:"/plugins/openapi" icon:"terminal" badge:"Interactivo" cta:"Explorar OpenAPI"
Documentación de endpoints en dos columnas amplias con ejemplos sincronizados y consola de API en vivo o simulada.
:::
:::
:::

### Mosaico con imagen de portada y mosaico con enlace externo

::: grids
::: grid
::: tile "Vista previa visual de la documentación" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"Plantilla" cta:"Ver plantilla Default"
Espaciado editorial limpio, cambio de paleta en vivo y navegación sin configuración.
:::
:::
::: grid
::: tile "docmd en GitHub" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"Código abierto" cta:"Ver repositorio"
Explora el código fuente del monorepo, las notas de lanzamiento y los complementos de la comunidad en GitHub.
:::
:::
:::

### Mosaicos independientes de ancho completo y estáticos

::: tile "Árbol de archivos y visor de diferencias" url:"/content/containers/diff" icon:"git-compare" cta:"Comparar diferencias"
Los mosaicos independientes se expanden con limpieza para cubrir la columna principal de lectura sin necesidad de envolverlos en una cuadrícula.
:::

::: tile "Mosaico de vista previa estático (sin enlace)" icon:"layers" badge:"Info"
Omite `url` cuando quieras mostrar una tarjeta destacada sin comportamiento de navegación.
:::
