---
title: "Valores por defecto sin configuración"
description: "Ejecuta docmd sin archivo de configuración: descubrimiento automático de carpetas Markdown, barra lateral generada, títulos H1, búsqueda sin conexión y ajustes predeterminados del tema."
type: concept
---

`docmd` funciona al instante sobre cualquier directorio con archivos Markdown sin necesidad de un `docmd.config.json`. Ejecutar `npx @docmd/core dev` o `npx @docmd/core build` descubre automáticamente tu carpeta de archivos `.md`, genera una barra lateral anidada, crea búsqueda sin conexión con MiniSearch, emite `llms.txt` y paquetes OKF, y guarda caché incremental en `.docmd/`.

## Orden de descubrimiento automático

Cuando no existe archivo de configuración, `docmd` aplica automáticamente estas heurísticas:

::: steps
1. **Directorio de origen**: comprueba `docs/`, `src/docs/`, `documentation/`, `content/` y, si no existen, usa el directorio actual (`.`).
2. **Versiones e idiomas**: detecta carpetas de versión (`v1`, `v09`) y carpetas de idioma de dos letras (`en`, `de`, `es`, `zh`).
3. **Navegación lateral**: construye un árbol anidado a partir de la estructura de carpetas, convirtiendo los nombres de archivo en títulos legibles (`getting-started.md` pasa a ser `Getting Started`).
4. **Archivos estáticos de raíz**: detecta `public/` (o `static/`) y copia archivos raíz como `CNAME` o `robots.txt` directamente a `site/`.
:::

## Convenciones recomendadas de carpetas

- **Nombres de archivo con guiones**: usa nombres en minúsculas separados por guiones (`quick-start.md`) para obtener URLs limpias y etiquetas legibles en la barra lateral.
- **Índices de sección**: coloca un `index.md` dentro de cada subcarpeta para que funcione como página principal de esa sección.
- **Recursos estáticos de raíz**: coloca `CNAME`, `robots.txt` o archivos de verificación dentro de `public/`.
- **Salida limpia de compilación**: los archivos compilados se escriben en `./site/` y la caché incremental en `./.docmd/` (ambos ignorados por defecto).

## Referencia de valores predeterminados

### Valores predeterminados de nivel raíz

| Propiedad | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `template` | `"default"` | Plantilla integrada Default UI v2 (`@docmd/ui`). |
| `engine` | `"js"` | Motor de ejecución en Node.js puro (`@docmd/engine-js`). |
| `minify` | `true` | Minifica la salida generada de CSS, JS y HTML. |
| `autoTitleFromH1` | `true` | Extrae el primer `# H1` cuando se omite `title` en el frontmatter. |
| `autoNav` | `true` | Genera automáticamente la barra lateral cuando se omite `navigation`. |
| `copyCode` | `true` | Añade botones de copiado a los bloques de código delimitados. |
| `pageNavigation` | `true` | Muestra enlaces de página anterior y siguiente al pie de las páginas de documentación. |
| `static` | Automático (`public/`) | Copia `public/` a la raíz del sitio; usa `false` para desactivarlo. |

### Valores predeterminados de diseño, tema y pie de página

| Propiedad | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `theme.palette` | `"default"` | Paleta de color base de la plantilla. |
| `theme.font` | `"default"` | Perfil tipográfico predeterminado (`default`, `editorial`, `geometric`, `mono`). |
| `theme.appearance` | `"system"` | Sigue la preferencia de modo claro u oscuro del sistema operativo (`system`, `light`, `dark`). |
| `theme.codeHighlight` | `true` | Resaltado de sintaxis en tiempo de compilación mediante `lite-hl`. |
| `layout.spa` | `true` | Navegación SPA en el cliente sin recargas completas de página. |
| `layout.transitions` | `true` | Fundido de contenido de `115ms` acelerado por GPU en las transiciones de página. |
| `layout.breadcrumbs` | `true` | Migas de pan contextuales encima de los títulos de página. |
| `layout.optionsMenu.position` | `"header"` | Coloca los controles de búsqueda y tema en la cabecera superior. |
| `layout.footer.style` | `"minimal"` | Pie de página de una línea con copyright, enlaces de salida (`llms.txt`, `OKF`, `Sitemap`, `RSS`) y marca. |

### Funciones opcionales

Estas funciones no emiten ningún recurso al cliente hasta que se configuran:

| Propiedad | Valor por defecto | Guía |
| :--- | :--- | :--- |
| `cloud` | `{ projectId: "", assistant: false }` | [Cloud Relay](./cloud.md) |
| `cookie` | `null` | [Consentimiento de cookies](./cookie-consent.md) |
| `layout.banners` | `null` | [Banner del sitio](./site-banner.md) |
| `layout.menubar` | `null` | [Barra de menú](./menubar.md) |
| `layout.focusMode` / `layout.print` | `false` | [Zonas de diseño e interfaz](./layout-ui.md) |
| `plugins.search.semantic` | `false` | [Plugin de búsqueda](../plugins/search.md) |

## Creación de una configuración inicial con `init`

Ejecuta `npx @docmd/core init` para generar un `docmd.config.json` listo para editar, ya configurado con `$schema`, `template`, `theme` y un bloque raíz `cloud`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Configuración general" url:"./index.md" icon:"settings" description:"Referencia completa de docmd.config.json y defineConfig en TypeScript." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"./cloud.md" icon:"cloud" description:"Conecta tu sitio estático a Cloud Relay para tener IA sin backend." /:::
    :::
:::
