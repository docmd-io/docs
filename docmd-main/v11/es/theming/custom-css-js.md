---
title: "Estilos y scripts personalizados"
description: "Inyecta archivos CSS y JavaScript personalizados en tu sitio de docmd para ampliar los estilos de diseño, la identidad de marca y el comportamiento en el cliente."
---

Aunque los temas de `docmd` ofrecen valores visuales predeterminados flexibles, puedes inyectar hojas de estilo y scripts interactivos personalizados mediante los arrays `theme.customCss` y `theme.customJs` en `docmd.config.json`.

## Configuración de estilos y scripts personalizados

Las hojas de estilo y los scripts del cliente se configuran de forma simétrica dentro del bloque `theme`:

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "customCss": [
      "/assets/css/branding.css"
    ],
    "customJs": [
      "/assets/js/feedback-widget.js"
    ]
  }
}
```

::: callout info title:"Compatibilidad con versiones anteriores" icon:history
En versiones anteriores de `docmd`, el JavaScript personalizado se configuraba mediante un array `"customJs"` en el nivel superior y el CSS personalizado mediante `"customCss"`. Ambas claves de nivel superior siguen funcionando como respaldo, aunque anidarlas dentro de `"theme"` es el estándar moderno recomendado.
:::

## Sobrescrituras con CSS personalizado

Usa `theme.customCss` para sobrescribir variables predeterminadas del tema o añadir nuevas reglas de diseño:

```json "docmd.config.json"
{
  "theme": {
    "customCss": [
      "/assets/css/branding.css"
    ]
  }
}
```

### Pasos de ejecución

1. Coloca tu archivo CSS dentro del directorio de recursos del proyecto (por ejemplo, `docs/assets/css/branding.css`).
2. `docmd` copia los recursos al directorio de salida durante la compilación e inyecta automáticamente las etiquetas `<link>` en la cabecera de cada página.
3. Los archivos CSS personalizados se cargan **después** de los estilos del tema, garantizando que tus reglas sobrescriban los valores predeterminados sin conflictos.

## Integración de JavaScript personalizado

Usa `theme.customJs` para inyectar scripts en el cliente que añadan interactividad o integren analítica de terceros:

```json "docmd.config.json"
{
  "theme": {
    "customJs": [
      "/assets/js/feedback-widget.js"
    ]
  }
}
```

### Ciclo de vida del enrutador SPA

Los scripts personalizados se cargan al final del elemento `<body>`. Como `docmd` funciona como una **Single Page Application (SPA)** durante la navegación del cliente:

* Al hacer clic en enlaces internos no se producen recargas completas de página.
* Los scripts que inspeccionan elementos del DOM o enlazan manejadores de eventos deben suscribirse a los eventos del ciclo de vida del enrutador SPA.

Para consultar todas las firmas de eventos y ejemplos de código, revisa la [API de navegador y eventos](../api/browser.md).

## Orden de cascada

Las hojas de estilo y los scripts se cargan en un orden predecible de tres etapas para que tus reglas personalizadas tengan siempre prioridad:

1. **Núcleo y tema**: primero se cargan los estilos base y las paletas de color.
2. **Plantillas y plugins**: a continuación se cargan las plantillas estructurales y los recursos de plugins.
3. **CSS y JS personalizados**: tus archivos `customCss` y `customJs` se cargan al final, asegurando que prevalezcan sobre los valores predeterminados.

Para profundizar en las personalizaciones estructurales del diseño, consulta [Plantillas](templates.md).

::: callout tip "Estilos personalizados bien delimitados" icon:lightbulb
Mantén tus recursos organizados separando los subdirectorios `/css` y `/js` dentro de `assets/`. Usar nombres de clase específicos en `branding.css` evita conflictos con las reglas de los contenedores internos de `docmd`.
:::
