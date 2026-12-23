---
title: "Referencia de frontmatter"
description: "Configura metadatos por página, diseños, campos de blog, visibilidad de indexación y ajustes SEO mediante frontmatter YAML."
type: reference
---

Declara anulaciones a nivel de página en frontmatter YAML entre delimitadores de tres guiones (`---`) al inicio de cualquier archivo Markdown o MDX. Todas las claves son opcionales; cuando se omite el frontmatter, `docmd` recurre a tu archivo global `docmd.config.json` y al primer encabezado `H1` de la página.

## Metadatos principales

| Clave | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `title` | `string` | Primer `H1` | Define el `<title>` HTML, las migas de pan, la entrada de búsqueda y el título de la página. |
| `description` | `string` | `seo.defaultDescription` | Metadescripción para motores de búsqueda, tarjetas sociales, `llms.txt` y manifiestos OKF. |
| `keywords` | `string[] \| string` | `[]` | Se inyecta en `<meta name="keywords">` y se extrae como etiquetas de concepto OKF. |
| `tags` | `string[] \| string` | `[]` | Etiquetas para los grafos de conocimiento OKF y filtros interactivos de `::: blogs`. |
| `type` | `string` | `"concept"` | Clasificación explícita de concepto OKF (por ejemplo, `guide`, `reference`, `plugin`, `api`). |

::: callout tip "Metadatos para búsqueda e IA" icon:sparkles
Define valores explícitos de `title` y `description` en cada página. Tanto la búsqueda en el cliente como los manifiestos `llms.txt` y OKF dependen de ellos para ordenar y resumir páginas con precisión.
:::

## Controles de diseño y vista

| Clave | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `layout` | `string` | `"doc"` | Estructura de página: `"doc"`, `"article"` (alias `"blog"`, `"post"`), `"landing"` (alias `"page"`, `"full"`), `"reference"` (alias `"api"`, `"api-reference"`) o `"blank"` (alias `"raw"`, `"none"`, `"no-style"`). |
| `template` | `string` | `template` global | Anula la plantilla activa (`default`, `classic`, `summer` o un paquete personalizado) solo para esta página. |
| `sidebar` | `boolean` | Predeterminado del diseño | Muestra u oculta explícitamente la barra lateral izquierda de navegación. |
| `toc` | `boolean \| "hidden"` | Predeterminado del diseño | Muestra u oculta la columna derecha de tabla de contenidos. |
| `pageNavigation` | `boolean` | `pageNavigation` global | Muestra u oculta los enlaces de paginación anterior/siguiente (alias `prevNext`). |
| `copyWidgets` | `boolean` | `copyWidgets` global | Muestra u oculta la barra de acciones Copiar Markdown / Preguntar a la IA (alias `pageActions`). |
| `footerActions` | `boolean` | `true` | Muestra u oculta las acciones de historial Git y editar esta página (alias `git`). |
| `hideTitle` | `boolean` | `false` | Evita renderizar automáticamente el título `H1` proveniente del frontmatter. |
| `titleSeparator` | `string` | `titleSeparator` global | Separador personalizado entre el título de la página y el título del sitio (por ejemplo, `"-"`, `"\|"`). |
| `titleAppend` | `boolean` | `true` | Establece `false` para omitir el título global del sitio en `<title>` y en las tarjetas sociales. |
| `headingIds` | `"nested" \| "github"` | `"nested"` | Anula `markdown.headingIds` para generar los IDs de anclaje en esta página. |
| `bodyClass` | `string` | `""` | Añade clases CSS personalizadas al elemento `<body>`. |
| `noStyle` | `boolean` | `false` | Alias clásico de `layout: blank`. Combínalo con `components:` para reactivar partes concretas de la interfaz. |

## Campos de artículos y blog

Se usan cuando `layout: article` está activo (o en cualquier archivo Markdown dentro de `/blog/` o `/articles/`):

| Clave | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `date` | `string` | `undefined` | Fecha de publicación ISO (`"2026-12-23"`) usada para ordenar cronológicamente y en `<pubDate>` del RSS. |
| `author` | `string \| object` | `undefined` | Nombre del autor u objeto `{ name, role, avatar }`. |
| `authorRole` | `string` | `undefined` | Rol abreviado cuando `author` es una cadena simple. |
| `authorAvatar` | `string` | `undefined` | URL abreviada de avatar cuando `author` es una cadena simple. |
| `cover` | `string` | `undefined` | URL de imagen de portada principal (alias `image`), también mostrada en tarjetas `::: blogs`. |
| `excerpt` | `string` | Primer párrafo | Resumen personalizado mostrado en listados `::: blogs` y canales RSS. |
| `readingTime` | `number` | Calculado automáticamente | Tiempo de lectura explícito en minutos. |
| `featured` | `boolean` | `false` | Marca la publicación para `::: blogs featured:true /:::`. |
| `draft` | `boolean` | `false` | Excluye la publicación de los listados `::: blogs` y los canales RSS. |
| `listed` | `boolean` | `true` | Establece `false` para mantener la URL accesible pero oculta en los listados. |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | Personaliza el enlace de regreso en el encabezado del artículo y la barra lateral. |
| `articleList` | `boolean` | `blog.articleList` | Muestra u oculta la barra izquierda de artículos recientes. |
| `share` | `boolean` | `blog.share` | Muestra u oculta la barra flotante de botones para compartir en redes sociales. |

## Indexación, SEO y anulaciones de complementos

| Clave | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `noindex` | `boolean` | `false` | Excluye la página de la indexación de búsqueda, `sitemap.xml`, `llms.txt` y paquetes OKF. |
| `llms` | `boolean` | `true` | Establece `false` para excluir la página únicamente de `llms.txt` y `llms-full.txt`. |
| `okf` | `boolean` | `true` | Establece `false` para excluir la página únicamente de los paquetes `/okf/`. |
| `aiBots` | `boolean` | `seo.aiBots` | Establece `false` para emitir directivas `noindex` dirigidas a rastreadores de IA. |
| `image` | `string` | `seo.openGraph.defaultImage` | URL de la imagen de vista previa social para OpenGraph y Twitter. |
| `canonicalUrl` | `string \| false` | Generada automáticamente | URL canónica personalizada, o `false` para omitir la etiqueta canónica. |
| `ldJson` | `object \| array` | `undefined` | Datos estructurados JSON-LD de Schema.org personalizados inyectados en `<head>`. |
| `seo` | `object` | `{}` | Anulaciones a nivel de página para `@docmd/plugin-seo`. |

## Activación selectiva de componentes en páginas en blanco

Cuando uses `layout: blank` (o `noStyle: true`), vuelve a activar partes específicas de la estructura mediante `components`:

```yaml
---
title: "Página de inicio personalizada"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

Consulta [Páginas en blanco (sin estilos)](../layouts/blank.md) para ver la matriz completa de componentes y el modo de sustitución de cadenas `data-i18n`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Descripción general de diseños" url:"../layouts/index.md" icon:"layout-template" description:"Explora los diseños doc, article, landing, referencia de API y blank." /:::
    :::
    ::: grid
        ::: tile "Artículos y blog" url:"../layouts/article.md" icon:"newspaper" description:"Configura valores globales del blog, canales RSS 2.0 y metadatos de artículos." /:::
    :::
    ::: grid
        ::: tile "Complemento SEO" url:"../plugins/seo.md" icon:"search-check" description:"Configura tarjetas OpenGraph, JSON-LD y reglas para bots de IA en todo el sitio." /:::
    :::
:::
