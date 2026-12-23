---
title: "Fuentes y marca"
description: "Configura paletas de color integradas, tokens personalizados de theme.palette, preajustes tipográficos, logotipos de marca y propiedades personalizadas CSS."
type: guide
---

Personaliza la identidad visual de tu sitio sin escribir una sola hoja de estilos mediante `theme.palette`, `theme.font` y `logo` en `docmd.config.json`, o sobrescribe propiedades personalizadas CSS si buscas un control más profundo.

## Paletas de color integradas

Cada plantilla oficial incluye paletas seleccionadas adaptadas a su diseño visual:

| Plantilla | Valores disponibles de `theme.palette` |
| :--- | :--- |
| `default` | `default`, `indigo`, `emerald`, `amber`, `rose`, `violet`, `slate`, `none` o un objeto de color personalizado |
| `classic` | `default`, `sky`, `ruby`, `retro` |
| `summer` | `default`, `terracotta`, `lagoon`, `marigold` |

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "default",
    "appearance": "system"
  }
}
```

## Objeto de paleta personalizado

En la plantilla Default, puedes pasar un objeto a `theme.palette` para definir los colores de marca claros y oscuros directamente en la configuración:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "palette": {
      "accent": "#0f766e",
      "accentDark": "#2dd4bf",
      "bg": "#ffffff",
      "bgDark": "#090b10"
    }
  }
}
```

## Preajustes tipográficos

Define `theme.font` en cualquiera de las tres plantillas oficiales para cambiar la tipografía del cuerpo y los encabezados:

| Preajuste | Estilo |
| :--- | :--- |
| `"default"` | Sans-serif geométrica limpia con código monoespaciado |
| `"editorial"` | Encabezados serif editoriales de alto contraste con cuerpo sans-serif nítido |
| `"geometric"` | Sans-serif geométrica moderna en encabezados y texto |
| `"mono"` | Estilo técnico de documentación centrado en tipografía monoespaciada |

## Logotipos de marca

Proporciona imágenes de logotipo emparejadas para modo claro y oscuro para que tu marca sea siempre legible en ambos temas:

```json "docmd.config.json"
{
  "logo": {
    "light": "assets/images/logo-dark.png",
    "dark": "assets/images/logo-light.png",
    "alt": "Acme Docs",
    "href": "/",
    "height": "28px"
  }
}
```

## Sobrescribir propiedades personalizadas CSS

Para una personalización visual más avanzada, registra una hoja de estilos en `theme.customCss` y sobrescribe las variables CSS principales (recuerda que los nombres de propiedades CSS siguen la ortografía estándar de CSS):

```css "assets/css/branding.css"
:root {
  --accent-color: #0369a1;
  --link-color: #0369a1;
  --link-color-hover: #075985;
  --image-border-radius: 10px;
  --image-shadow: 0 6px 20px -6px rgba(15, 23, 42, 0.12);
}

:root[data-theme="dark"] {
  --accent-color: #38bdf8;
  --link-color: #38bdf8;
  --link-color-hover: #7dd3fc;
}
```

Consulta la referencia de variables CSS de cada plantilla ([Default](/templates/default/css-variables/), [Classic](/templates/classic/css-variables/), [Summer](/templates/summer/css-variables/)) para ver la lista completa de tokens.

## Relacionado

::: grids
    ::: grid
        ::: tile "Resumen de plantillas" url:"./templates.md" icon:"layout-template" description:"Compara las plantillas Default, Classic y Summer y previsualiza sus paletas en vivo." /:::
    :::
    ::: grid
        ::: tile "CSS y JS personalizados" url:"./custom-css-js.md" icon:"file-code" description:"Carga hojas de estilo personalizadas y scripts del cliente con limpieza." /:::
    :::
:::
