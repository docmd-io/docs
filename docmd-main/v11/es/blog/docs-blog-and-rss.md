---
title: "Cómo lanzar un blog técnico y un feed RSS junto a tu documentación"
description: "Publica artículos de ingeniería, historiales de cambios, filtros por etiquetas, barra de compartir y un feed RSS 2.0 automático dentro de tu proyecto docmd."
layout: article
date: "2026-12-05"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["Blog", "Diseños"]
cover: "/assets/images/blog/docs-blog-and-rss.webp"
backLabel: "Volver al blog"
---

Mantener un blog de ingeniería en un CMS aparte genera fricción inmediata: los autores tienen que aprender un segundo editor, los fragmentos de código pierden consistencia en el resaltado de sintaxis y los lectores no pueden buscar a la vez en la documentación y en los anuncios. En `docmd` v0.11, los blogs y los feeds RSS 2.0 vienen integrados directamente en el compilador principal.

## Paso 1: Configura los valores globales del blog

Añade un bloque `blog` de nivel raíz y un enlace en la barra de menú dentro de `docmd.config.json`:

```json "docmd.config.json"
{
  "blog": {
    "enabled": true,
    "title": "Acme Engineering Blog",
    "description": "Release notes, architecture deep dives, and migration guides.",
    "path": "/blog",
    "rss": true,
    "rssInFooter": true,
    "share": true,
    "articleList": true
  },
  "layout": {
    "menubar": {
      "enabled": true,
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "Blog", "url": "/blog/" }
      ]
    }
  }
}
```

## Paso 2: Crea la página índice del blog

Crea `blog/index.md` usando `layout: landing` y el contenedor autocerrado `::: blogs`:

```markdown "docs/blog/index.md"
---
title: "Blog"
description: "Engineering notes and product updates."
layout: landing
pageNavigation: false
copyWidgets: false
footerActions: false
---

# Blog

::: blogs view:grid limit:8 cols:2 filter:true /:::
```

Los lectores obtienen una cuadrícula adaptable de tarjetas (o puedes cambiar a `view:list` para un archivo editorial compacto), chips de filtrado instantáneo por etiqueta en el cliente y paginación automática.

## Paso 3: Escribe tu primer artículo

Cualquier archivo Markdown dentro de `blog/` (o en cualquier ruta con `layout: article`) recibe una columna de lectura centrada, estimación automática de tiempo de lectura, lista lateral izquierda de entradas recientes, barra fija para compartir y enlaces cronológicos a artículos más recientes y anteriores:

```markdown "docs/blog/shipping-v1.md"
---
title: "Shipping v1.0"
description: "Highlights from our first stable release."
layout: article
date: "2026-12-23"
author:
  name: "Ada Lovelace"
  role: "Engineering"
tags: ["Release", "Engineering"]
cover: "/assets/images/blog/v1-cover.webp"
---

Empieza a escribir en Markdown estándar con acceso completo a los contenedores `::: code-group`, `::: diff` y `::: changelog`.
```

## Feed RSS 2.0 automático

Siempre que tu sitio incluya al menos un artículo que no sea borrador, `docmd build` genera un feed RSS 2.0 válido con enlace propio Atom en `/blog/feed.xml`, inyecta `<link rel="alternate" type="application/rss+xml">` en `<head>` y añade una insignia **RSS** en el pie de página junto a `llms.txt`, `OKF` y `Sitemap`.

## Lecturas adicionales

- [Guía de artículos, blog y RSS](../layouts/article.md)
- [Contenedor de blogs y artículos](../content/containers/blogs.md)
- [Configuración de la barra de menú](../configuration/menubar.md)
