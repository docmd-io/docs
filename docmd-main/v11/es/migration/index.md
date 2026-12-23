---
title: "Guía de migración"
description: "Migra documentación desde Docusaurus, MkDocs, VitePress, Starlight, Mintlify, GitBook y otras 14 herramientas a docmd con npx @docmd/core migrate --auto."
type: guide
---

Migra un sitio de documentación existente desde **Docusaurus, MkDocs, VitePress, Astro Starlight, Mintlify, GitBook, ReadMe, Sphinx, Docsify, Nextra, Hugo, Jekyll u otras 8 plataformas** a `docmd` con un solo comando: `npx @docmd/core migrate --auto`. Añade `--dry-run` para previsualizar todos los cambios previstos en la configuración, la barra lateral y el frontmatter antes de modificar archivos; los alias de avisos de VitePress y Docusaurus (`:::tip`, `:::warning`, `:::note`) funcionan de forma nativa sin reescribir el Markdown.

![Ilustración de migración de documentación](/assets/images/docs/migration-overview.webp){.size-large .align-centre}

## Comando de migración automática

Ejecuta `migrate --auto` dentro de tu repositorio de documentación actual (añade `--dry-run` primero para revisar los cambios previstos sin escribir archivos):

::: code-group
```bash [Detección automática]
npx @docmd/core migrate --auto
```
```bash [Vista previa en seco]
npx @docmd/core migrate --auto --dry-run
```
```bash [Plataforma explícita]
npx @docmd/core migrate --from docusaurus
# o bandera abreviada:
npx @docmd/core migrate --docusaurus
```
```bash [Actualizar configuración antigua de docmd]
npx @docmd/core migrate --upgrade
```
:::

## Qué se migra automáticamente

- **Configuración**: extrae el título del sitio, la URL base, el logotipo, el favicon, la apariencia del tema y los enlaces sociales o de repositorio hacia `docmd.config.json`.
- **Árbol de navegación**: convierte las barras laterales de cada plataforma (`sidebars.js`, `mkdocs.yml`, `.vitepress/config.ts`, `mint.json`, `SUMMARY.md`, `_sidebar.md`) a `navigation.json`.
- **Markdown y frontmatter**: normaliza las claves del frontmatter, conserva los enlaces relativos y asigna los avisos habituales (`:::note`, `:::tip`, `:::warning`, `:::danger`, `:::details`) directamente a contenedores nativos de `docmd`.
- **Idiomas y versiones**: detecta carpetas multiidioma y directorios de documentación versionada cuando están presentes.

## Plataformas compatibles

### Frameworks de React y MDX

| Plataforma | Bandera CLI | Configuración detectada | Ajustes manuales habituales |
| :--- | :--- | :--- | :--- |
| **Docusaurus** | `--docusaurus` | `docusaurus.config.*`, `sidebars.*` | Los `<Tabs>` / `<Callout>` nativos de MDX funcionan con `@docmd/plugin-mdx`; sustituye widgets personalizados de React |
| **Mintlify** | `--mintlify` | `mint.json` / `docs.json` | Asigna `<ParamField>` / `<ResponseField>` a `::: param` y especificaciones OpenAPI a `::: openapi` |
| **Nextra** | `--nextra` | `theme.config.*`, `_meta.json` | Los componentes integrados `<Callout>`, `<Cards>`, `<Steps>` y `<Tabs>` funcionan directamente mediante `@docmd/plugin-mdx` |
| **Fumadocs** | `--fumadocs` | `meta.json`, `source.config.*` | Sustituye diseños de Next.js App Router por `layout: doc` / `landing` / `reference` |
| **Vocs** | `--vocs` | `vocs.config.*` | Verifica importaciones personalizadas de React y etiquetas de grupos de código |
| **GitBook** | `--gitbook` | `SUMMARY.md`, `.gitbook.yaml` | Convierte bloques Liquid `{% hint %}` / `{% tabs %}` a `::: callout` y `::: tabs` |

### Generadores de Vue y Vite

| Plataforma | Bandera CLI | Configuración detectada | Ajustes manuales habituales |
| :--- | :--- | :--- | :--- |
| **VitePress** | `--vitepress` | `.vitepress/config.*` | Los avisos (`::: tip`, `::: details`) funcionan de forma nativa; sustituye bloques Vue `<script setup>` personalizados |
| **VuePress** | `--vuepress` | `.vuepress/config.*` | Sustituye componentes antiguos de Vue por contenedores nativos o `::: playground` |
| **Rspress** | `--rspress` | `rspress.config.*`, `_meta.json` | Verifica componentes MDX personalizados y la sintaxis de grupos de código |
| **Docus** | `--docus` | `app.config.*`, `content/` | Convierte bloques Nuxt MDC `::alert` a `::: callout` |

### Generadores de Astro, Go, Ruby y Rust

| Plataforma | Bandera CLI | Configuración detectada | Ajustes manuales habituales |
| :--- | :--- | :--- | :--- |
| **Astro Starlight** | `--starlight` | `astro.config.*` | Los avisos (`:::note`, `:::caution`) funcionan de forma nativa; sustituye `<Aside>` / `<CardGrid>` o asígnalos con `@docmd/plugin-mdx` |
| **Hugo** | `--hugo` | `hugo.toml` / `config.yaml` | Convierte shortcodes de Go (`{{< notice >}}`) a `::: callout` o `::: tabs` |
| **Jekyll** | `--jekyll` | `_config.yml` | Sustituye etiquetas Liquid `{% include %}` por Markdown estándar o variables |
| **mdBook** | `--mdbook` | `book.toml`, `src/SUMMARY.md` | Revisa directivas `{{#include ...}}` (usa `::: playground src="..."` o `::: diff before="..."`) |
| **Docsify** | `--docsify` | `index.html`, `_sidebar.md` | Elimina las etiquetas de script del entorno cliente; las rutas se compilan a HTML estático |

### Plataformas de Python, API y wikis

| Plataforma | Bandera CLI | Configuración detectada | Ajustes manuales habituales |
| :--- | :--- | :--- | :--- |
| **MkDocs** | `--mkdocs` | `mkdocs.yml` | Convierte bloques Python-Markdown `!!! note` y `=== "Tab"` a `::: callout` y `::: tabs` |
| **ReadMe** | `--readme` | Exportaciones OpenAPI + Markdown | Combina `::: openapi` con `layout: reference` para consolas de API interactivas |
| **Fern** | `--fern` | `docs.yml` | Conecta especificaciones OpenAPI con contenedores `::: openapi` y `::: param` |
| **Redocly** | `--redocly` | `redocly.yaml`, `sidebars.yaml` | Inserta especificaciones directamente con `::: openapi ./spec.yaml /:::` |
| **GitHub Wiki** | `--github-wiki` | `_Sidebar.md`, `Home.md` | Cambia `[[Wiki Links]]` a enlaces Markdown relativos estándar |

## Previsualiza y verifica tras la migración

Ejecuta una compilación local y una auditoría de estado justo después de migrar para detectar enlaces rotos, shortcodes sin migrar o recursos faltantes:

```bash
npx @docmd/core dev
npx @docmd/core build && npx @docmd/core doctor
```

::: callout tip "Actualizar desde versiones anteriores de docmd" icon:sparkles
Ejecuta `npx @docmd/core migrate --upgrade` dentro de un proyecto existente de `docmd` para reescribir automáticamente claves heredadas (`siteTitle`, `theme.name`, `noStyle`, `projects`) al esquema actual v0.11.
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Migrar desde Docusaurus (Blog)" url:"../blog/migrating-from-docusaurus.md" icon:"newspaper" description:"Recorrido completo para trasladar un sitio de Docusaurus en producción a docmd en menos de 10 minutos." /:::
    :::
    ::: grid
        ::: tile "Doctor y auditoría de seguridad" url:"../reference/doctor.md" icon:"shield-check" description:"Audita enlaces rotos, claves de configuración y calidad de salida tras migrar." /:::
    :::
    ::: grid
        ::: tile "Componentes MDX" url:"../content/mdx.md" icon:"component" description:"Mantén en funcionamiento tus etiquetas JSX <Callout>, <Card>, <Tabs> y <Steps>." /:::
    :::
:::
