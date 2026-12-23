---
title: "Estructura del proyecto"
description: "Cómo docmd asigna carpetas, archivos Markdown, recursos estáticos y espacios de trabajo a URLs limpias y navegación."
type: concept
---

`docmd` trata tu sistema de archivos como la fuente de verdad. Las carpetas se convierten en segmentos de URL, los archivos Markdown en rutas limpias sin extensiones `.html`, y los recursos compartidos se resuelven siguiendo una cascada predecible.

## Estructura de proyecto estándar

Al ejecutar `npx @docmd/core init` se crea una estructura clara que separa el contenido Markdown, los recursos estáticos, la configuración y la salida generada:

::: filetree "Proyecto estándar"
my-docs/
  docs/ # Páginas Markdown fuente (src por defecto)
    index.md # Página principal -> /
    getting-started.md # Página -> /getting-started/
  public/ # Archivos estáticos de raíz detectados automáticamente (CNAME, robots.txt)
  assets/ # Recursos web copiados a site/assets/
    css/ # Hojas de estilo personalizadas
    js/ # Scripts personalizados para navegador
    images/ # Logotipos, diagramas y portadas
  **docmd.config.json** # Configuración central con validación $schema
  .docmd/ # Caché incremental de compilación (en .gitignore)
  site/ # Salida de compilación de producción (en .gitignore)
  package.json
:::

::: callout info "Detección del archivo de configuración" icon:settings
`docmd` busca la configuración en este orden: `docmd.config.jsonc`, `docmd.config.json`, `docmd.config.ts`, `docmd.config.js`, `docmd.config.mjs` y `config.js`. Usa `docmd.config.json` o `docmd.config.ts` para disfrutar de validación de esquema y autocompletado en el editor.
:::

## Asignación de directorios y URL

Cada archivo Markdown dentro de `src` se compila en una URL limpia con formato de directorio:

| Archivo fuente | URL de salida | Propósito |
| :--- | :--- | :--- |
| `docs/index.md` | `/` | Página de inicio raíz |
| `docs/api.md` | `/api/` | Página de nivel superior |
| `docs/guides/setup.md` | `/guides/setup/` | Página de sección anidada |
| `docs/guides/index.md` | `/guides/` | Página índice de sección |

Si una página omite `title` en su frontmatter YAML, `docmd` extrae automáticamente el primer encabezado `H1` (controlado por `autoTitleFromH1`, activado por defecto).

## Estructura de espacio de trabajo multiproyecto

Para publicar varios proyectos de documentación (como un producto principal, SDKs y demos de plantillas) bajo un único dominio y una sola compilación `site/`, coloca un `docmd.config.json` raíz encima de los directorios de tus proyectos:

::: filetree "Monorepo de espacio de trabajo"
my-docs-hub/
  **docmd.config.json** # Configuración raíz del espacio de trabajo y valores compartidos
  assets/ # Recursos compartidos heredados por todos los proyectos
    css/
    images/
  main-docs/ # Proyecto raíz (prefix: "/")
    docmd.config.json # Anulaciones a nivel de proyecto
    index.md
  sdk-docs/ # Proyecto secundario (prefix: "/sdk")
    docmd.config.json # Anulaciones a nivel de proyecto
    index.md
  site/ # Salida única consolidada (/ y /sdk/)
:::

### Reglas de herencia del espacio de trabajo

- **Configuración en cascada**: Las claves raíz como `template`, `cloud`, `layout.banners` y `plugins` actúan como valores por defecto. Cada subproyecto anula únicamente lo que necesita.
- **Prioridad de recursos**: Los archivos compartidos en la carpeta raíz `assets/` están disponibles en todos los proyectos. Si un proyecto tiene un archivo local en `assets/` con la misma ruta, este tiene prioridad.
- **Salida consolidada**: Un solo `docmd build` compila todos los proyectos en `./site/` con cambio de navegación unificado y sin necesidad de enrutamiento con proxy inverso.

## Relacionado

::: grids
    ::: grid
        ::: tile "Configuración de espacios de trabajo" url:"../configuration/workspaces.md" icon:"layers" description:"Configura grupos de proyectos, demos ocultas y el selector de proyectos." /:::
    :::
    ::: grid
        ::: tile "Gestión de recursos" url:"../theming/assets-management.md" icon:"image" description:"Administra archivos raíz en public/, recursos replicados y rutas estáticas." /:::
    :::
    ::: grid
        ::: tile "Frontmatter" url:"../content/frontmatter.md" icon:"file-text" description:"Controla títulos de página, diseños, metadatos y visibilidad." /:::
    :::
:::
