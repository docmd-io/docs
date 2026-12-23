---
title: "Barra de menú"
description: "Configura enlaces de navegación superior, menús desplegables anidados, enlaces solo con icono a la derecha e integración en una cabecera fija unificada."
type: reference
---

`layout.menubar` añade navegación superior transversal para secciones como `Docs`, `API`, `Blog`, `Cloud` y enlaces sociales con iconos. En la plantilla Default, activar la barra de menú la fusiona limpiamente dentro de la única cabecera superior fija.

## Esquema de configuración

```json "docmd.config.json"
{
  "layout": {
    "menubar": {
      "enabled": true,
      "position": "top",
      "left": [
        { "text": "Docs", "url": "/" },
        { "text": "API", "url": "/api/" },
        { "text": "Blog", "url": "/blog/" },
        {
          "type": "dropdown",
          "text": "Ecosystem",
          "items": [
            { "text": "Cloud Relay", "url": "https://cloud.docmd.io", "description": "Zero-backend BYOK AI portal", "external": true },
            { "text": "Live Editor", "url": "https://live.docmd.io", "description": "Browser Markdown studio", "external": true }
          ]
        }
      ],
      "right": [
        { "icon": "message-circle", "url": "https://github.com/orgs/docmd-io/discussions", "external": true, "ariaLabel": "Discussions" },
        { "icon": "github", "url": "https://github.com/docmd-io/docmd", "external": true, "ariaLabel": "GitHub" }
      ]
    }
  }
}
```

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | Activa la barra de menú. |
| `position` | `"top" \| "header"` | `"top"` | Fija en la parte superior del viewport o en línea sobre la cabecera de página (Classic y Summer). |
| `left` | `MenubarItem[]` | `[]` | Elementos alineados a la izquierda. |
| `right` | `MenubarItem[]` | `[]` | Elementos alineados a la derecha (se muestran antes de los controles de búsqueda y tema). |

## Tipos de elementos admitidos

Cada elemento en `left` o `right` acepta `text` (alias `title`), `url` (alias `path`), `icon`, `ariaLabel`, `description`, `external` e `items`:

- **Enlace estándar**: proporciona `text` y `url` (además de `icon` y `external: true` opcionales).
- **Enlace de utilidad solo con icono**: omite `text` y define `icon` y `ariaLabel` (ideal para iconos de GitHub, Discussions, Discord o Live Editor en `right`).
- **Título de marca**: establece `"type": "title"` para renderizar un enlace de cabecera de marca destacado.
- **Desplegable anidado**: establece `"type": "dropdown"` con un arreglo `items`; cada subelemento admite una línea opcional `description` debajo de su etiqueta.

## Cabecera superior unificada en la plantilla Default

En la plantilla Default, activar `layout.menubar` fusiona tus enlaces dentro de la única cabecera superior fija en lugar de apilar dos barras:

- **Los elementos de la izquierda** se colocan justo después del logotipo y se desplazan horizontalmente con bordes suavizados si superan el ancho disponible.
- **Los elementos de la derecha** se muestran antes de los controles de búsqueda, cambio de tema y patrocinio, separados por una línea vertical fina.
- **Menú móvil**: por debajo de `1024px`, todos los enlaces y desplegables de la barra de menú se integran automáticamente en el panel lateral desplegable.

Las plantillas Classic y Summer renderizan barras independientes con `position: "top"` y `position: "header"`.

## Ubicación del menú de utilidades y estilos

Para colocar los controles globales de búsqueda y tema dentro de una barra de menú independiente (Classic/Summer), define `layout.optionsMenu.position` como `"menubar"`. Puedes personalizar las variables de la barra de menú mediante CSS propio:

```css
:root {
  --menubar-h: 46px;
  --menubar-bg: var(--bg-color);
  --menubar-border: var(--border-color);
  --menubar-text: var(--text-color);
}
```

## Relacionado

::: grids
    ::: grid
        ::: tile "Zonas de diseño e interfaz" url:"./layout-ui.md" icon:"layout" description:"Configura cabeceras, menús de opciones, barra del TOC y pies de página." /:::
    :::
    ::: grid
        ::: tile "Banner del sitio" url:"./site-banner.md" icon:"megaphone" description:"Añade anuncios superiores descartables encima de la barra de menú." /:::
    :::
:::
