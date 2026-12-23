---
title: "Plugin SEO"
description: "Optimiza tu sitio de documentación para la indexación en buscadores, tarjetas sociales y control de rastreadores de IA."
---

El plugin `@docmd/plugin-seo` genera metadatos HTML semánticos y etiquetas de vista previa para redes sociales en cada página de tu sitio. Garantiza que tu documentación sea fácil de descubrir en buscadores, esté bien estructurada para plataformas sociales y cumpla con tus políticas de rastreadores de IA.

## Opciones de configuración

Configura los valores predeterminados de SEO para todo el sitio en `docmd.config.json`. Los ajustes en el frontmatter de cada página sobrescriben los valores globales.

| Opción | Tipo | Valor por defecto | Descripción técnica |
| :--- | :--- | :--- | :--- |
| `defaultDescription` | `string` | `null` | Descripción de respaldo para páginas sin descripción explícita en el frontmatter. |
| `titleSeparator` | `string` | `"-"` | Separador entre el título de la página y el título del sitio en `<title>` y tarjetas sociales. Se añaden espacios automáticamente (`" - "`). También puede configurarse en `layout.titleSeparator`. |
| `titleAppend` | `boolean` | `true` | Añade el título del sitio al título de la página. Establece `false` para mostrar solo el título de la página. También puede definirse en `layout.titleAppend`. |
| `breadcrumbs` | `boolean` | `true` | Inyecta automáticamente datos estructurados JSON-LD `BreadcrumbList` de Schema.org en todas las páginas que no sean la raíz. |
| `organization` | `object` | `null` | Datos estructurados `Organization` de Schema.org (`name`, `url`, `logo`, `sameAs`) inyectados en la página raíz/portada del sitio. |
| `webSite` | `object \| boolean` | `true` | Datos estructurados `WebSite` de Schema.org con `SearchAction` para enlaces de sitio emitidos en la portada. |
| `aiBots` | `boolean` | `true` | Permite (`true`) o bloquea (`false`) rastreadores web de entrenamiento de IA (GPTBot, ChatGPT-User, Google-Extended, CCBot). |
| `openGraph` | `object` | `null` | Metadatos sociales de Open Graph (Facebook, LinkedIn). |
| `twitter` | `object` | `null` | Ajustes de tarjetas de Twitter (X), incluidos el identificador de cuenta y el tipo de tarjeta. |

### Ejemplo de configuración global de SEO

```json "docmd.config.json"
{
  "layout": {
    "titleSeparator": "-",
    "titleAppend": true
  },
  "plugins": {
    "seo": {
      "defaultDescription": "Documentación técnica completa de la plataforma docmd.",
      "breadcrumbs": true,
      "organization": {
        "name": "docmd",
        "url": "https://docmd.io",
        "logo": "https://docmd.io/assets/images/docmd-logo.png",
        "sameAs": [
          "https://github.com/docmd-io/docmd",
          "https://x.com/docmd_io"
        ]
      },
      "aiBots": false,
      "twitter": {
        "siteUsername": "@docmd_io",
        "cardType": "summary_large_image"
      }
    }
  }
}
```

## Capacidades principales

* **`robots.txt` automatizado**: genera un archivo `robots.txt` estándar en la raíz de salida con las ubicaciones de mapas del sitio y las reglas para bots de IA.
* **Generación inteligente de extractos**: extrae automáticamente los primeros 150 caracteres del cuerpo del documento si no se define una descripción de página.
* **Control de bots de IA**: establece `aiBots: false` para bloquear recolectores de entrenamiento de IA mientras sigues permitiendo rastreadores de motores de búsqueda.
* **Emisión de URLs canónicas**: inyecta elementos `<link rel="canonical">` para evitar problemas de indexación duplicada. Establece `canonicalUrl: false` en el frontmatter para suprimirlo.
* **Tarjetas sociales**: genera etiquetas de Open Graph y Twitter Card con títulos de página y separadores coherentes.
* **Datos estructurados (JSON-LD)**: inyecta esquemas `BreadcrumbList`, `Organization` y `WebSite` (Sitelinks SearchAction), con soporte para cargas `ldJson` personalizadas en el frontmatter.

## Orden de resolución del archivo robots.txt

El plugin SEO evalúa `robots.txt` siguiendo este orden de prioridad de arriba abajo:

1. **Raíz del sitio compilado** (`site/robots.txt`): se comprueba primero; si existe, se conserva su contenido.
2. **Carpeta de recursos fuente** (`assets/robots.txt`): si está presente en el directorio de recursos fuente, se copia automáticamente a la raíz de salida (`site/robots.txt`).
3. **Valor generado automáticamente**: si no se encuentra ningún archivo personalizado, `docmd` genera `robots.txt` de forma dinámica según la configuración del plugin.

Organización de archivos recomendada:

```text
my-docs/
├── assets/
│   └── robots.txt  # Define aquí tus reglas personalizadas
├── index.md
└── docmd.config.json
```

## Sobrescrituras de SEO por página

Sobrescribe los valores predeterminados globales de SEO para documentos concretos usando el [frontmatter de la página](../content/frontmatter.md):

```yaml
---
title: "Arquitectura avanzada del motor"
noindex: true # Oculta la página en los índices de motores de búsqueda
seo:
  keywords: ["docmd", "architecture", "engine"]
  aiBots: true # Permite rastreadores de IA en esta página
  ldJson: true # Inyecta el esquema Article
---
```

::: callout tip "Configuración de URL base" icon:link
Define la propiedad `url` en `docmd.config.json` (por ejemplo, `https://docs.docmd.io`) para generar enlaces canónicos absolutos válidos y URLs completas en las imágenes de vistas previas sociales.
:::
