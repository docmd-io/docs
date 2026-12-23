---
title: "Diseño de página de inicio"
description: "Crea portadas de producto y páginas de presentación de ancho completo conservando la cabecera del sitio, la búsqueda, el selector de tema y el pie de página."
type: guide
---

Usa `layout: landing` (alias `page`, `full`) para portadas de producto de ancho completo, galerías de presentación e índices de blog. Tanto la barra lateral izquierda como la tabla de contenidos derecha se ocultan por defecto, mientras que la cabecera del sitio, la barra de menú, la búsqueda, el selector de tema y el pie de página permanecen intactos.

## Página de inicio básica

Combina `layout: landing` con los contenedores `::: hero`, `::: grids` y `::: tile`:

```markdown
---
title: "Te damos la bienvenida a Acme Docs"
description: "Documentación y guías del SDK de Acme."
layout: landing
---

::: hero layout:split glow:true
# Crea APIs confiables

Publica servicios con tipado seguro y sin código repetitivo.

::: button "Inicio rápido" url:"/getting-started/quick-start" icon:"rocket" /:::

== side
![Arquitectura de Acme](/assets/images/hero-preview.webp)
:::

::: grids
    ::: grid
        ::: tile "Inicio rápido" url:"/getting-started/quick-start" icon:"rocket" description:"Compila tu primer sitio de documentación en menos de un minuto." /:::
    :::
    ::: grid
        ::: tile "Referencia de API" url:"/layouts/reference" icon:"terminal" description:"Explora endpoints REST con consolas interactivas." /:::
    :::
    ::: grid
        ::: tile "Blog" url:"/blog/" icon:"newspaper" description:"Artículos técnicos en profundidad y guías de migración." /:::
    :::
:::
```

## Controles de interfaz predeterminados

`layout: landing` conserva la cabecera del sitio, la barra de menú, el modal de búsqueda, el cambio de tema y el pie de página de ancho completo, al tiempo que oculta las migas de pan, los enlaces de página anterior/siguiente, los botones de copia, las acciones Git del pie de página y la barra flotante del asistente de IA. Puedes sobrescribir cualquiera de estos elementos individualmente en el frontmatter (`pageNavigation`, `copyWidgets`, `footerActions`, `sidebar`, `toc`).

## Cuándo elegir landing o blank

- Elige **`layout: landing`** cuando quieras contenedores Markdown de ancho completo que hereden la cabecera, la navegación, la búsqueda y el pie de página de tu plantilla.
- Elige **`layout: blank`** cuando vayas a construir una página de marketing en HTML/CSS a medida con navegación propia o reemplazo de cadenas `data-i18n`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Secciones Hero" url:"../content/containers/hero.md" icon:"sparkles" description:"Crea encabezados divididos y carruseles hero directamente en Markdown." /:::
    :::
    ::: grid
        ::: tile "Mosaicos de vista previa" url:"../content/containers/tile.md" icon:"layout-grid" description:"Crea tarjetas enlazadas con iconos e imágenes de portada." /:::
    :::
    ::: grid
        ::: tile "En blanco (sin estilos)" url:"./blank.md" icon:"file-code" description:"Elimina toda la interfaz de la plantilla para páginas HTML/CSS a medida." /:::
    :::
:::
