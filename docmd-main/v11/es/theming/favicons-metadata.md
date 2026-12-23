---
title: "Favicons y metadatos"
description: "Configura los favicons del sitio, tarjetas OpenGraph y metadatos de Twitter en docmd para redes sociales y motores de búsqueda."
---

Los favicons personalizados y los metadatos de OpenGraph garantizan que tu documentación luzca profesional cuando se guarda en marcadores, en pestañas del navegador o al compartirse en redes sociales y canales de mensajería.

## Configuración del favicon

Coloca tu archivo de favicon (por ejemplo, `favicon.svg` o `favicon.ico`) en el directorio `assets/` y configura la propiedad `favicon` en `docmd.config.json`:

```json "docmd.config.json"
{
  "title": "Documentation Core",
  "favicon": "/assets/favicon.svg"
}
```

`docmd` gestiona automáticamente la resolución de rutas y los parámetros de invalidación de caché durante la compilación.

## Metadatos globales de SEO y redes sociales

Configura el [Plugin SEO](../plugins/seo.md) integrado en `docmd.config.json` para generar etiquetas meta y tarjetas de vista previa en redes sociales para todo el sitio:

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "seo": {
      "defaultDescription": "Documentación técnica para docmd.",
      "openGraph": {
        "defaultImage": "/assets/og-banner.png"
      },
      "twitter": {
        "siteUsername": "@docmd_io",
        "cardType": "summary_large_image"
      }
    }
  }
}
```

## Sobrescrituras de metadatos por página

Sobrescribe los valores globales de SEO en páginas concretas usando la propiedad `seo` en el [frontmatter de la página](../content/frontmatter.md):

```yaml
---
title: "Anuncio de lanzamiento importante"
description: "Resumen de las nuevas funcionalidades introducidas en docmd."
seo:
  image: "/assets/v09-banner.png"
  keywords: ["lanzamiento", "v09", "documentación", "rendimiento"]
---
```

::: callout tip "Favicons multiresolución" icon:lightbulb
La opción de nivel superior `favicon` cubre las necesidades principales del navegador. Si necesitas conjuntos multiresolución (como iconos Apple Touch o manifiestos web de Android), inyecta etiquetas `<link>` adicionales mediante plugins personalizados o espacios de cabecera de plantilla.
:::
