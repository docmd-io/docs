---
title: "Zonas de diseño e interfaz"
description: "Configura cabeceras, formato de títulos, botones de acción de página, barra de utilidades del TOC, atajos de teclado, modo enfoque, menú de opciones y pies de página."
type: reference
---

Cada página de `docmd` se compone de seis zonas de diseño configuradas bajo `layout` en `docmd.config.json`: barra de menú, cabecera, barra lateral, área de contenido, tabla de contenidos (TOC) y pie de página.

## Cabecera y formato de títulos

Controla la visibilidad de la cabecera superior, las migas de pan y los separadores de `<title>` en el navegador:

```json "docmd.config.json"
{
  "layout": {
    "header": { "enabled": true },
    "breadcrumbs": true,
    "titleSeparator": "-",
    "titleAppend": true
  }
}
```

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `layout.header.enabled` | `boolean` | `true` | Muestra u oculta la barra superior persistente. |
| `layout.breadcrumbs` | `boolean` | `true` | Muestra las migas de pan jerárquicas encima del título de página. |
| `layout.titleSeparator` | `string` | `"-"` | Separador colocado con espacios entre el título de la página y el título del sitio. |
| `layout.titleAppend` | `boolean` | `true` | Añade el título global del sitio a `<title>` y a las tarjetas sociales. |
| `layout.spa` | `boolean` | `true` | Activa el enrutamiento SPA en cliente sin recargas completas. |
| `layout.transitions` | `boolean` | `true` | Activa transiciones suaves de opacidad del contenido entre páginas. |

Usa `hideTitle: true` o `titleAppend: false` en el frontmatter para personalizar páginas individuales.

## Acciones de página y widgets de copia

Encima de cada artículo en la plantilla Default, unas píldoras de acción compactas se expanden al pasar el cursor para mostrar **Copiar** (Markdown, contexto de IA, URL de página), **Exportar** (`.md`, `.txt`, `.json`, Imprimir/PDF) y **Preguntar a la IA** (enlaces directos de prompt para **ChatGPT**, **Claude**, **Gemini**, **Grok**, **Cursor** y **GitHub Copilot**):

```json "docmd.config.json"
{
  "layout": {
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true,
      "aiShare": true
    },
    "print": false
  }
}
```

- `copyWidgets.enabled`: desactiva toda la fila de acciones cuando es `false`.
- `copyWidgets.raw` / `context` / `aiShare`: activa o desactiva cada acción del menú de forma individual.
- `print`: desactivado por defecto; cuando es `true`, añade una acción Imprimir/PDF junto a los widgets de copia y dentro del modo enfoque.

## Barra de utilidades del TOC

En pantallas de escritorio (`> 1240px`) con la plantilla Default, el panel derecho del TOC ancla una barra inferior de utilidades que incluye:

- **Última actualización**: se despliega en el sitio para mostrar una lista de **Commits recientes** impulsada por `@docmd/plugin-git`.
- Acciones rápidas **Editar esta página** y **Volver arriba**.
- **Barra acoplada de prompt de IA**: cuando `cloud.assistant` o `plugins.ai` están activos, el asistente se acopla al final de la columna del TOC y se abre hacia arriba como un panel emergente de chat.

## Atajos de teclado

La navegación por teclado integrada funciona en las plantillas Default, Classic y Summer e ignora automáticamente las pulsaciones mientras escribes en campos de formulario o diálogos abiertos:

| Atajo | Acción |
| :--- | :--- |
| <kbd>?</kbd> | Abrir o cerrar el diálogo con la chuleta de atajos de teclado |
| <kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd> | Abrir el diálogo de búsqueda |
| <kbd>Cmd/Ctrl</kbd>+<kbd>I</kbd> | Enfocar o abrir el asistente de IA |
| <kbd>[</kbd> | Plegar o desplegar la barra lateral |
| <kbd>T</kbd> | Alternar apariencia clara / oscura |
| <kbd>←</kbd> / <kbd>→</kbd> | Navegar a la página anterior / siguiente |
| <kbd>G</kbd> y luego <kbd>T</kbd> | Desplazarse al inicio de la página |
| <kbd>Alt</kbd>+<kbd>F</kbd> | Activar o desactivar el modo enfoque (si está habilitado) |
| <kbd>Esc</kbd> | Cerrar el diálogo activo, menú o modo enfoque |

## Modo enfoque

El modo enfoque oculta barras laterales, cabeceras, columna del TOC y widgets flotantes para leer sin distracciones:

```json "docmd.config.json"
{
  "layout": {
    "focusMode": true
  }
}
```

Está desactivado (`false`) por defecto. Cuando se activa, aparece un botón en el menú de opciones y <kbd>Alt</kbd>+<kbd>F</kbd> abre el modo enfoque con una barra flotante mínima (Imprimir si está habilitado, cambio de tema y Salir).

## Menú de opciones

`layout.optionsMenu` ubica los controles globales de utilidad (**Búsqueda**, **Cambio de tema**, **Modo enfoque** y **Patrocinar**):

```json "docmd.config.json"
{
  "layout": {
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true,
        "focusMode": false,
        "sponsor": "https://github.com/sponsors/docmd-io"
      }
    }
  }
}
```

Valores válidos para `position`: `"header"` (por defecto), `"menubar"`, `"sidebar-top"` o `"sidebar-bottom"`. Si la zona de destino está desactivada, las utilidades se reubican automáticamente en `"sidebar-top"`.

## Pie de página

Elige entre `minimal` (barra de una sola línea, valor por defecto) y `complete` (directorio en varias columnas):

```json "docmd.config.json"
{
  "layout": {
    "footer": {
      "style": "complete",
      "description": "Documentation built with docmd.",
      "copyright": "© 2026 Acme Inc.",
      "branding": true,
      "outputLinks": true,
      "columns": [
        {
          "title": "Community",
          "links": [
            { "text": "GitHub", "url": "https://github.com/docmd-io/docmd", "external": true }
          ]
        }
      ]
    }
  }
}
```

Usa `"outputLinks": false` para ocultar las píldoras automáticas de salidas legibles por máquina en el pie de página (`llms.txt`, `OKF`, `Sitemap`, `RSS`).

## Relacionado

::: grids
    ::: grid
        ::: tile "Configuración de la barra de menú" url:"./menubar.md" icon:"panel-top" description:"Configura enlaces a la izquierda, desplegables anidados y utilidades solo con icono a la derecha." /:::
    :::
    ::: grid
        ::: tile "Configuración de navegación" url:"./navigation.md" icon:"list-tree" description:"Organiza grupos de barra lateral, insignias y migas de pan." /:::
    :::
    ::: grid
        ::: tile "Banner del sitio" url:"./site-banner.md" icon:"megaphone" description:"Coloca barras de anuncios y tarjetas de aviso en la barra lateral o en el TOC." /:::
    :::
:::
