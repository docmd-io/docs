---
title: "Diseños de página"
description: "Cambia cualquier página Markdown entre los diseños doc, article, landing, reference y blank mediante el frontmatter en todas las plantillas de docmd."
type: concept
---

Cada plantilla de `docmd` (`default`, `classic` y `summer`) incluye cinco diseños de página integrados que se controlan desde la clave `layout` del frontmatter YAML. Combina páginas de documentación, artículos editoriales de blog, referencias de API amplias, páginas de inicio y lienzos HTML personalizados en un mismo proyecto.

![Ilustración de composición modular de diseños de página](/assets/images/docs/layouts-system.webp){.size-large .align-centre}

## Diseños integrados

| Diseño | Alias | Barra lateral | Índice derecho (TOC) | Uso ideal |
| :--- | :--- | :---: | :---: | :--- |
| `doc` *(por defecto)* | - | Visible | Visible | Guías técnicas y referencias estándar |
| `reference` | `api`, `api-reference` | Visible | Oculto | Consolas OpenAPI amplias, referencias de SDK y tablas densas de parámetros |
| `article` | `blog`, `post` | Oculta (carril de entradas recientes) | Oculto (carril para compartir) | Artículos de blog, registros de cambios y publicaciones técnicas extensas |
| `landing` | `page`, `full` | Oculta | Oculto | Portadas de producto, índices de blog y cuadrículas de presentación |
| `blank` | `raw`, `none`, `no-style`, `noStyle: true` | Oculta | Oculto | Páginas HTML/CSS personalizadas sin interfaz de plantilla, con activación opcional de `components:` |

## Sobrescrituras explícitas por página

Cada diseño aplica valores predeterminados adecuados para los elementos de interfaz, pero puedes sobrescribir piezas concretas desde el frontmatter:

```yaml
---
title: "Guía personalizada"
layout: article
sidebar: true
toc: true
share: false
pageNavigation: false
---
```

Opciones de interfaz compatibles para sobrescribir: `sidebar`, `toc`, `pageNavigation` (`prevNext`), `copyWidgets` (`pageActions`), `footerActions` (`git`), `articleList` y `share`.

## Explora los diseños

::: grids
    ::: grid
        ::: tile "Diseño de referencia de API" url:"./reference.md" icon:"terminal" badge:"GET" description:"Lienzo amplio de dos columnas con detección automática de OpenAPI e insignias de método HTTP en la navegación." /:::
    :::
    ::: grid
        ::: tile "Artículos y blog" url:"./article.md" icon:"newspaper" description:"Columna de lectura editorial, configuración global de blog, fuentes RSS 2.0 y metadatos de artículos." /:::
    :::
    ::: grid
        ::: tile "Páginas de inicio" url:"./landing.md" icon:"layout-dashboard" description:"Páginas de marketing y presentación de ancho completo manteniendo la cabecera y el pie de página del sitio." /:::
    :::
    ::: grid
        ::: tile "En blanco (sin estilos)" url:"./blank.md" icon:"file-code" description:"Lienzo HTML sin elementos de plantilla con activación granular de componentes y modo de cadenas data-i18n." /:::
    :::
:::
