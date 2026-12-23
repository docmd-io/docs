---
title: "Configuración"
description: "Configura docmd usando docmd.config.json, JSONC o defineConfig tipado en TypeScript para plantillas, navegación, localización, versionado, espacios de trabajo, blog y Cloud Relay."
---

Configura un sitio de `docmd` con `docmd.config.json`, `docmd.config.jsonc` (con comentarios y comas finales) o un archivo tipado `docmd.config.ts` / `docmd.config.js`. Todos los ajustes son opcionales: omite cualquier clave para heredar los valores predeterminados sin configuración de `docmd` y declara solo lo que tu proyecto necesite personalizar (marca, plantillas, paletas, navegación, `blog`, `cloud`, `i18n`, `versions`, `workspace` y `plugins`).

![Ilustración del panel de manifiesto de configuración](/assets/images/docs/configuration-overview.webp){.size-large .align-centre}

## Formatos de archivo de configuración

`docmd` admite `docmd.config.jsonc` y `docmd.config.json`. Ambos formatos permiten comentarios de una línea (`//`), comentarios multilínea (`/* */`) y comas finales:

```jsonc "docmd.config.jsonc"
{
  "$schema": "./node_modules/@docmd/core/schema/docmd.schema.json",

  // Marca del sitio y dirección canónica
  "title": "My Technical Docs",
  "url": "https://docs.example.com",

  /* Directorios de origen y salida de compilación */
  "src": "docs",
  "out": "site",
  "base": "/",
}
```

Para configuraciones dinámicas que requieren variables de entorno o lógica programática, `docmd.config.ts` y `docmd.config.js` ofrecen autocompletado completo en TypeScript y detección de errores tipográficos mediante `defineConfig`, `DocmdConfig` y `UserConfig` (exportados tanto por `@docmd/core` como por `@docmd/api`).

Para usar los ejemplos siguientes con autocompletado y comprobación de tipos, instala `@docmd/core` en tu proyecto con `npm install -D @docmd/core`. Si ejecutas docmd sin instalación local, utiliza el ejemplo en JSON o JSONC anterior.

::: code-group
```typescript [TypeScript]
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: process.env.DOCS_TITLE || 'My Technical Docs',
  src: 'docs',
  out: 'site',
  template: 'default',
  theme: {
    palette: 'indigo',
    appearance: 'system'
  }
});
```
```javascript [JavaScript]
/** @type {import('@docmd/core').UserConfig} */
const config = {
  title: process.env.DOCS_TITLE || 'My Technical Docs',
  src: 'docs',
  out: 'site'
};

module.exports = config;
```
:::

## Ajustes principales

Estas propiedades de nivel raíz configuran las rutas base y las opciones globales del compilador:

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `title` | `String` | `"Documentation"` | Título formal del sitio que se muestra en la navegación y en las pestañas del navegador. |
| `template` | `String` | `"default"` | Plantilla de diseño activa (`"default"`, `"classic"`, `"summer"` o cualquier paquete `@docmd/template-*`). |
| `url` | `String` | `""` | URL canónica del sitio. Esencial para SEO, generación del sitemap y metadatos OpenGraph. |
| `src` | `String` | `"docs"` | Directorio relativo que contiene los archivos Markdown (`.md`) de origen. |
| `out` | `String` | `"site"` | Ruta relativa donde el compilador genera el paquete estático de producción. |
| `base` | `String` | `"/"` | Prefijo de ruta raíz de la URL (por ejemplo, `/docs/` cuando se aloja en una subcarpeta). |
| `exclude` | `String[]` | `[]` | Patrones glob estilo gitignore para archivos y directorios excluidos de la compilación, herramientas MCP y validación de enlaces. Por ejemplo, `["archive/**", "drafts/*.md"]`. |
| `tmp` | `String` | `null` | Directorio temporal para la caché de compilación. Por defecto usa una carpeta temporal aislada del sistema. |
| `engine` | `String` | `"js"` | Motor de ejecución: `"js"` (por defecto), `"rust"` o `"python"`. Consulta [Motores](../engines/index.md). |
| `cloud` | `Object` | `{ projectId: "", assistant: false }` | Conexión unificada con Cloud Relay (`projectId`, `assistant`). Consulta [Cloud Relay](./cloud.md). |
| `blog` | `Object` | `{ enabled: true, path: "/blog", rss: true }` | Ajustes globales de blog, barra de artículos y feed RSS 2.0. Consulta [Artículos y blog](../layouts/article.md). |
| `versions` | `Object` | `false` | Configuración de enrutamiento y selector para documentación multiversión. Consulta [Versionado](./versioning.md). |
| `i18n` | `Object` | `false` | Enrutamiento multiidioma y cadenas de interfaz. Consulta [Localización](./localisation/index.md). |
| `workspace` | `Object` | `undefined` | Manifiesto y selector de espacios de trabajo multiproyecto. Consulta [Espacios de trabajo](./workspaces.md). |
| `redirects` | `Object` | `{}` | Mapa de redirecciones HTML estáticas (`{ "/old": "/new" }`). Consulta [Redirecciones](./redirects.md). |
| `cookie` | `Boolean \| Object` | `null` | Banner opcional de consentimiento de cookies. Consulta [Consentimiento de cookies](./cookie-consent.md). |
| `plugins` | `Object` | `{}` | Mapa de configuración de plugins núcleo y opcionales. Consulta [Plugins](../plugins/index.md). |
| `static` | `String \| String[] \| Boolean` | `undefined` | Recursos estáticos de raíz que se copian tal cual a la salida. Detecta automáticamente la carpeta `public/` por defecto. Usa `false` para desactivarlo. |
| `serve` | `Object` | `{ "host": "127.0.0.1", "port": 3000 }` | Configuración de host y puerto para el servidor de producción `docmd serve`. |

::: callout info title:"Compatibilidad hacia atrás" icon:history
`docmd` mantiene compatibilidad total con manifiestos de configuración anteriores:
- Las claves raíz heredadas (`siteTitle`, `siteUrl`, `srcDir`, `outputDir`) se mapean automáticamente a las claves modernas (`title`, `url`, `src`, `out`).
- `customJs` y `customCss` se mapean a `theme.customJs` y `theme.customCss`.
- `htmlPolicy` se mapea a `security.html`.
- `focusMode` y `print` en la raíz se mapean a `layout.focusMode` y `layout.print`.
:::

## Marca e identidad

Configura logotipos, favicons y hojas de estilos o scripts personalizados en cliente:

```json "docmd.config.json"
{
  "logo": {
    "light": "assets/images/logo-dark.png",
    "dark": "assets/images/logo-light.png",
    "href": "/",
    "alt": "Company Logo",
    "height": "32px"
  },
  "favicon": "assets/favicon.ico",
  "template": "default",
  "theme": {
    "palette": "indigo",
    "font": "default",
    "appearance": "system",
    "customCss": [
      "/assets/css/branding.css"
    ],
    "customJs": [
      "/assets/js/feedback.js"
    ]
  }
}
```

## Diseño de interfaz y comportamiento

Configura cabeceras, barras laterales, ubicación de la búsqueda, selector de tema y herramientas de lectura:

```json "docmd.config.json"
{
  "layout": {
    "spa": true,
    "header": {
      "enabled": true
    },
    "sidebar": {
      "collapsible": true,
      "defaultCollapsed": false
    },
    "optionsMenu": {
      "position": "header",
      "components": {
        "search": true,
        "themeSwitch": true
      }
    },
    "focusMode": false,
    "print": false,
    "copyCode": true,
    "pageNavigation": true,
    "copyWidgets": {
      "enabled": true,
      "raw": true,
      "context": true
    }
  }
}
```

Consulta la guía [Zonas de diseño e interfaz](./layout-ui.md) para ver todas las opciones de personalización visual.

## Políticas de contenido y seguridad

Ajusta cómo analiza Markdown `docmd` y cómo aplica la seguridad HTML:

```json "docmd.config.json"
{
  "minify": true,
  "autoTitleFromH1": true,
  "markdown": {
    "headingIds": "nested",
    "breaks": true,
    "linkify": true,
    "typographer": true,
    "linkifyDefaultScheme": "https"
  },
  "security": {
    "html": "allow"
  }
}
```

| Opción | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `minify` | `Boolean` | `true` | Minifica el HTML, CSS y JS compilados para lograr el máximo rendimiento de carga. |
| `autoTitleFromH1` | `Boolean` | `true` | Usa el primer encabezado `# H1` del documento como título cuando se omite `title` en el frontmatter. |
| `markdown.headingIds` | `String` | `"nested"` | Estrategia de generación de IDs de ancla para encabezados: `"nested"` (jerarquía contextual por defecto) o `"github"` (slugs planos compatibles con GitHub preservando doble guion en puntuación). También puede sobrescribirse por página en el frontmatter. |
| `markdown.breaks` | `Boolean` | `true` | Convierte los saltos de línea simples en `<br>`. Usa `false` si ajustas manualmente las líneas a 80 columnas. |
| `markdown.linkify` | `Boolean` | `true` | Convierte automáticamente URLs en texto plano y dominios sueltos en enlaces clicables. Usa `false` para desactivar el autoenlazado. |
| `markdown.typographer` | `Boolean` | `true` | Activa sustituciones tipográficas neutras de comillas, guiones y símbolos. Usa `false` para dejar el texto literal. |
| `markdown.linkifyDefaultScheme` | `String` | `"https"` | Esquema de URL antepuesto a dominios sin protocolo (p. ej., `github.com` → `https://github.com`). Usa `"http"` solo en entornos internos o heredados sin HTTPS. |
| `security.html` | `String` | `"allow"` | Modo de saneamiento de HTML: `"allow"`, `"escape"` o `"strip"`. Consulta la [Guía de seguridad](./security.md). |
| `layout.copyCode` | `Boolean` | `true` | Muestra un botón "Copiar código" en los bloques de código con resaltado de sintaxis. |
| `layout.pageNavigation` | `Boolean` | `true` | Muestra los enlaces de navegación "Anterior" y "Siguiente" al final de cada página. |
| `layout.focusMode` | `Boolean` | `false` | Activa el modo de lectura sin distracciones con atajo de teclado (`Alt+F`). |
| `layout.print` | `Boolean` | `false` | Activa el botón de impresión en la fila de acciones del artículo y en la barra del modo enfoque. |

::: callout info "Integración de Git en lugar de editLink" icon:git-branch
La configuración independiente `editLink` se ha unificado en el [plugin nativo de Git](../plugins/git.md), que muestra enlaces de edición, fechas de commit y metadatos de colaboradores.
:::
