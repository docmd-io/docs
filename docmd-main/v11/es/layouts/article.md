---
title: "Artículos, blog y RSS"
description: "Publica artículos de ingeniería y anuncios junto a tu documentación con layout: article, configuración global de blog y canales RSS 2.0 automáticos."
type: guide
---

Usa `layout: article` (alias `blog`, `post`) para publicar guías extensas, anuncios de lanzamiento y artículos técnicos dentro de cualquier sitio de `docmd`. Por defecto, el diseño de artículo oculta la barra lateral de documentación y la tabla de contenidos derecha, centra el texto en una columna editorial de lectura, muestra una columna izquierda de artículos recientes y una barra fija para compartir, y genera automáticamente un canal RSS 2.0.

## Descubrimiento de artículos y frontmatter

`docmd` registra una página como artículo de blog cuando se cumple cualquiera de estas condiciones:

- Su frontmatter establece `layout: article` (o `blog` / `post`).
- El archivo reside dentro de `/blog/` o `/articles/` (excluyendo `index.md`).

Define `draft: true` o `listed: false` para omitir una publicación de los listados y canales RSS.

```yaml
---
title: "Lanzamiento de búsqueda vectorial multilingüe sin conexión"
description: "Cómo docmd indexa más de 200 idiomas en 22 MB a 93 MB sin base de datos vectorial externa."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Mantenedora principal"
tags: ["Búsqueda", "Ingeniería"]
cover: "/assets/images/blog/semantic-search.webp"
---
```

### Frontmatter admitido para artículos

| Campo | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `layout` | `"article" \| "blog" \| "post"` | - | Activa el diseño editorial de artículo y registra la publicación. |
| `date` | `string` | `undefined` | Fecha de publicación ISO (`YYYY-MM-DD`) usada para ordenar y en `<pubDate>` del RSS. |
| `author` | `string \| object` | `undefined` | Nombre del autor u objeto `{ name, role?, avatar? }`. |
| `authorRole` / `authorAvatar` | `string` | `undefined` | Cadenas abreviadas cuando `author` es una cadena simple. |
| `tags` | `string[] \| string` | `[]` | Etiquetas temáticas mostradas en el encabezado y en los filtros interactivos de `::: blogs`. |
| `cover` | `string` | `undefined` | URL de imagen de portada principal (alias `image`), también mostrada en tarjetas `::: blogs`. |
| `excerpt` | `string` | Primer párrafo | Texto resumen para listados y `<description>` en RSS. |
| `readingTime` | `number` | Calculado automáticamente | Tiempo de lectura explícito en minutos. |
| `featured` | `boolean` | `false` | Marca el artículo para `::: blogs featured:true /:::`. |
| `draft` | `boolean` | `false` | Excluye el artículo de los listados y de la salida RSS. |
| `listed` | `boolean` | `true` | Mantiene la página accesible mediante URL directa sin mostrarla en listados. |
| `backUrl` / `backLabel` | `string` | `"/blog"` / `"Back to Blog"` | Personaliza el enlace de navegación de regreso. |
| `articleList` | `boolean` | `blog.articleList` | Activa o desactiva la columna izquierda de artículos recientes en esta publicación. |
| `share` | `boolean` | `blog.share` | Activa o desactiva la barra flotante para compartir en esta publicación. |

## Configuración global del blog

Configura los valores globales de blog y RSS en el bloque de nivel superior `blog` de `docmd.config.json`:

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Architecture notes, migrations, and release deep dives.",
    "path": "/blog",
    "rss": true,
    "rssInFooter": true,
    "railLimit": 12,
    "share": true,
    "articleList": true,
    "pageNavigation": true
  }
}
```

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Activa el descubrimiento de artículos y la generación de canales RSS. |
| `title` | `string` | `"<title> Blog"` | `<title>` del canal RSS. |
| `description` | `string` | `""` | `<description>` del canal RSS. |
| `path` | `string` | `"/blog"` | Ruta base para el índice del blog y `feed.xml`. |
| `rss` | `boolean` | `true` | Genera un canal RSS 2.0 con enlace propio Atom en `<path>/feed.xml` (hasta 50 publicaciones recientes) y añade `<link rel="alternate" type="application/rss+xml">` en `<head>`. |
| `rssInFooter` | `boolean` | `true` | Muestra un enlace **RSS** en las insignias de salida del pie de página junto a `llms.txt`, `OKF` y `Sitemap`. |
| `railLimit` | `number` | `12` | Número máximo de publicaciones mostradas en la columna izquierda de artículos. |
| `share` | `boolean` | `true` | Activa la barra fija para compartir (Copiar enlace, X, LinkedIn, Reddit, Hacker News y correo electrónico). |
| `articleList` | `boolean` | `true` | Muestra la columna izquierda de publicaciones recientes en pantallas de escritorio. |
| `pageNavigation` | `boolean` | `true` | Renderiza navegación cronológica **Newer post** / **Older post** al final del artículo. |

## Crear una página índice del blog

Crea `blog/index.md` combinando `layout: landing` con el contenedor `::: blogs`:

```markdown
---
title: "Blog"
description: "Guías de ingeniería y novedades del producto."
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenedor de blogs y artículos" url:"../content/containers/blogs.md" icon:"layout-grid" description:"Configura vistas de cuadrícula o lista, paginación, filtros por etiqueta y ordenación." /:::
    :::
    ::: grid
        ::: tile "Blog de docmd" url:"../blog/index.md" icon:"newspaper" description:"Explora ejemplos reales con layout: article y canal RSS automático." /:::
    :::
:::
