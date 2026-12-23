---
title: "Plantillas"
description: "Cómo funcionan las plantillas de docmd, su orden de prioridad de resolución, los slots de diseño y los enlaces a la documentación oficial de cada plantilla."
---

En `docmd`, las **Plantillas** controlan la arquitectura HTML del diseño (cabecera, barra lateral, TOC, pie de página, navegación y slots) como paquetes independientes. Cada plantilla declara sus propias paletas, preajustes tipográficos y tokens CSS a través de su descriptor de plugin.

![Ilustración de la arquitectura de plantillas](/assets/images/docs/templates-showcase.webp){.size-large .align-centre}

## Plantillas oficiales

Cada plantilla oficial cuenta con su propio proyecto de documentación dedicado dentro del grupo **Templates** en el selector de proyectos:

::: grids
    ::: grid
        ::: card title:"Plantilla Default" icon:sparkles
        Integrada en `@docmd/ui`. Diseño moderno con paletas seleccionadas, preajustes tipográficos y sin paquetes adicionales.

        ::: button "Abrir documentación de Default" /templates/default/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Plantilla Classic" icon:layout-template
        Empaquetada como `@docmd/template-classic`. Conserva el diseño con barra lateral anterior a 0.11.0 con las paletas Sky, Ruby y Retro.

        ::: button "Abrir documentación de Classic" /templates/classic/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Plantilla Summer" icon:sun
        Empaquetada como `@docmd/template-summer`. Diseño luminoso con barra superior, búsqueda centrada y cuatro atmósferas cálidas (`default`, `terracotta`, `lagoon`, `marigold`).

        ::: button "Abrir documentación de Summer" /templates/summer/ /:::
        ::: /card
    ::: /grid
::: /grids

## Seleccionar una plantilla

Define la clave de nivel superior `template` en `docmd.config.json`. La plantilla `default` funciona directamente; instala plantillas externas con `docmd add`:

```bash
npx @docmd/core add template-classic
# o
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

### Sobrescrituras por página y por sección

Sobrescribe la plantilla para patrones glob de URL concretos mediante `templates` en la configuración, o página por página en el frontmatter:

```markdown
---
title: "Historial de lanzamientos"
template: "classic"
---
```

## Cadena de prioridad de resolución

| Prioridad | Origen | Ejemplo |
| :--- | :--- | :--- |
| **1** | `frontmatter.template` | `template: "summer"` |
| **2** | `config.templates[glob]` | `"blog/*": "template-blog"` |
| **3** | `config.template` | `"template": "classic"` |
| **4** | `config.theme.template` *(alias heredado)* | `"theme": { "template": "summer" }` |
| **5** | Respaldo integrado | Plantilla Default incluida en `@docmd/ui` |

## Slots de diseño compatibles

Las plantillas pueden sobrescribir cualquiera de los 12 slots de interfaz de diseño mientras heredan el resto de `@docmd/ui`:

| Slot | Ruta parcial por defecto | Propósito |
| :--- | :--- | :--- |
| `layout` | `templates/layout.ejs` | Estructura HTML principal del documento |
| `404` | `templates/404.ejs` | Página de error No encontrado |
| `toc` | `templates/toc.ejs` | Barra lateral de tabla de contenidos |
| `navigation` | `templates/navigation.ejs` | Árbol principal de navegación lateral |
| `footer` | `templates/partials/footer.ejs` | Parcial del pie de página del sitio |
| `menubar` | `templates/partials/menubar.ejs` | Barra de menú superior de navegación |
| `options-menu` | `templates/partials/options-menu.ejs` | Menú de búsqueda, tema y acciones |
| `project-switcher` | `templates/partials/project-switcher.ejs` | Selector agrupado de espacios de trabajo multiproyecto |
| `version-dropdown` | `templates/partials/version-dropdown.ejs` | Desplegable selector de versiones |
| `language-switcher` | `templates/partials/language-switcher.ejs` | Selector de idioma/localización |
| `banner` | `templates/partials/banner.ejs` | Banner de anuncios |
| `cookie-consent` | `templates/partials/cookie-consent.ejs` | Banner de consentimiento de cookies |

::: callout info "Aislamiento de páginas en blanco" icon:info
Las páginas con `layout: blank` (o el legado `noStyle: true`) omiten por completo las plantillas activas y se renderizan con la estructura mínima `no-style.ejs`.
:::

## Orden de cascada

1. **CSS de plantilla**: `docmd-main.css` (por defecto) o la hoja de estilos de la plantilla activa (`classic.css`, `summer.css`).
2. **CSS de paleta y fuente**: hoja ligera única declarada mediante `PluginDescriptor.paletteCss`, cargada automáticamente solo cuando hay una paleta o fuente distinta a la predeterminada.
3. **CSS y JS personalizados**: `theme.customCss` y `customJs` siempre se cargan en último lugar.

## Recursos relacionados

- [SDK de plantillas](../api/templates.md): crea y publica tu propio paquete de plantilla con paletas personalizadas.
- [Estilos y scripts personalizados](custom-css-js.md): aplica CSS o JS adicional sobre cualquier plantilla.
- [Apariencia clara y oscura](light-dark-mode.md): configura `theme.appearance`.
