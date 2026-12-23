---
title: "Apariencia clara y oscura"
description: "Configura la apariencia clara, oscura o del sistema por defecto, los controles de cambio y los selectores CSS data-theme sin parpadeos en todas las plantillas de docmd."
type: guide
---

Cada plantilla de `docmd` incluye tokens de color emparejados para modo claro y oscuro junto con un script de inicialización en línea que evita parpadeos al cargar. Controla el modo predeterminado mediante `theme.appearance` en `docmd.config.json`.

## Apariencia predeterminada

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default"
  }
}
```

| Valor | Comportamiento |
| :--- | :--- |
| `"system"` *(por defecto)* | Sigue automáticamente la preferencia `prefers-color-scheme` del sistema operativo del lector. |
| `"light"` | Arranca en modo claro independientemente de la preferencia del sistema operativo. |
| `"dark"` | Arranca en modo oscuro independientemente de la preferencia del sistema operativo. |

## Control de cambio de tema

El selector claro/oscuro de la cabecera viene activado por defecto. Para ocultarlo y fijar tu sitio a una sola apariencia, establece `layout.optionsMenu.components.themeSwitch` en `false`:

```json "docmd.config.json"
{
  "theme": {
    "appearance": "dark"
  },
  "layout": {
    "optionsMenu": {
      "components": {
        "themeSwitch": false
      }
    }
  }
}
```

Quienes leen también pueden pulsar <kbd>T</kbd> en cualquier punto de la página para alternar entre modo claro y oscuro.

## Atributo HTML y sobrescrituras CSS

Antes del primer pintado, `docmd` establece `data-theme="light"` o `data-theme="dark"` en el elemento raíz `<html>` (`:root`). Apunta al modo oscuro con claridad en tu hoja de estilos personalizada:

```css "assets/css/custom.css"
:root {
  --accent-color: #0369a1;
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --bg-color: #090b10;
}
```

## Persistencia

Cuando un lector cambia manualmente entre modo claro y oscuro, su elección se guarda en `localStorage` y se restaura de forma síncrona antes de pintar el CSS en cada carga posterior, evitando destellos blancos.

## Relacionado

::: grids
    ::: grid
        ::: tile "Fuentes y marca" url:"./fonts-branding.md" icon:"palette" description:"Configura paletas integradas, tokens de color personalizados y preajustes tipográficos." /:::
    :::
    ::: grid
        ::: tile "CSS y JS personalizados" url:"./custom-css-js.md" icon:"file-code" description:"Carga hojas de estilo personalizadas y scripts del cliente compatibles con SPA." /:::
    :::
:::
