---
title: "Iconos"
description: "Resumen del sistema de iconos de docmd: iconos SVG Lucide integrados, contenedores en línea ::: icon, iconos de barra lateral e integración con Iconify."
type: concept
---

`docmd` incluye de forma nativa toda la colección de iconos **Lucide** como SVG en línea sin dependencias, y admite más de 200 000 iconos adicionales mediante `@docmd/plugin-iconify`. Los iconos heredan automáticamente el color actual del texto y no requieren descargar fuentes de iconos externas.

## Dónde puedes usar iconos

| Ubicación | Ejemplo | Referencia |
| :--- | :--- | :--- |
| **Navegación lateral** | `{ "title": "Search", "path": "/plugins/search", "icon": "search" }` | [Navegación](../configuration/navigation.md) |
| **Barra de menú superior** | `{ "icon": "github", "url": "...", "ariaLabel": "GitHub" }` | [Barra de menú](../configuration/menubar.md) |
| **Markdown en línea y en bloque** | `::: icon check color:success /:::` | [Contenedor de iconos](../content/containers/icons.md) |
| **Contenedores y banners** | `::: callout tip "Nota" icon:"sparkles"`, `banners.top.icon` | [Contenedores](../content/containers/index.md) |
| **Colecciones de Iconify** | `iconify:mdi:rocket-launch`, `iconify:solar:sparkles-bold-duotone` | [Plugin Iconify](../plugins/iconify.md) |

## Iconos Lucide integrados

Usa cualquier nombre de icono en formato kebab-case de [lucide.dev/icons](https://lucide.dev/icons) siempre que se acepte una opción `icon`:

```json "navigation.json"
[
  { "title": "Primeros pasos", "path": "/getting-started/quick-start", "icon": "rocket" },
  { "title": "Referencia de API", "path": "/api/", "icon": "code-2" }
]
```

## Iconos en línea en Markdown y banners

Usa el contenedor autocerrado `::: icon` para incrustar iconos de Lucide o Iconify directamente dentro de frases, celdas de tablas, encabezados o banners del sitio:

```markdown
Compilación verificada ::: icon check-circle color:success /::: con cero advertencias.
```

Consulta el [Contenedor de iconos](../content/containers/icons.md) para ver tamaños (de `xs` a `xl`), colores, enlaces y grosores de trazo.

## Colecciones ampliadas de Iconify

Para acceder a Material Design, Tabler, Phosphor, Solar, Heroicons o logotipos de marcas (`simple-icons`), activa `@docmd/plugin-iconify` en `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {}
  }
}
```

A continuación, antepón `iconify:<coleccion>:<nombre>` a cualquier nombre de icono (los iconos se guardan automáticamente en caché en `.docmd/cache/icons/`).

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenedor de iconos" url:"../content/containers/icons.md" icon:"sparkles" description:"Sintaxis completa y ejemplos en vivo para usar ::: icon en línea y en bloque." /:::
    :::
    ::: grid
        ::: tile "Plugin Iconify" url:"../plugins/iconify.md" icon:"shapes" description:"Instala, guarda en caché y personaliza más de 200 000 iconos de Iconify." /:::
    :::
:::
