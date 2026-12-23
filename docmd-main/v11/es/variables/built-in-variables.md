---
title: "Variables integradas"
description: Referencia completa de todas las variables integradas sin configuración que docmd proporciona automáticamente durante la compilación y en tiempo de ejecución.
---

`docmd` registra automáticamente un amplio conjunto de variables integradas en cada compilación. Estas variables no requieren ninguna configuración y pueden utilizarse de inmediato en contenido Markdown, banners de plantillas, avisos de copyright en el pie de página y etiquetas meta.

## Variables de sistema y compilación

| Variable | Alias | Valor de ejemplo | Descripción |
| :--- | :--- | :--- | :--- |
| `docmd.version` | `DOCMD_VERSION` | `0.11.0` | La versión actual del compilador de `docmd` que ejecuta la compilación. |
| `docmd.buildYear` | `BUILD_YEAR` | `2026` | El año calendario de 4 dígitos en que se compiló la documentación. |
| `docmd.buildDate` | `BUILD_DATE` | `2026-10-31` | La fecha calendario ISO (`YYYY-MM-DD`) de la compilación. |
| `docmd.buildTime` | `BUILD_TIME` | `2026-10-31T10:50:00Z` | La marca de tiempo UTC ISO 8601 completa de la compilación. |

::: callout info "Variables del sistema en vivo" icon:sparkles
Estas variables se renderizan en vivo durante esta compilación de la documentación:
- **Versión del compilador:** `v{{ docmd.version }}`
- **Año calendario de compilación:** `{{ docmd.buildYear }}`
- **Marca de tiempo de compilación:** `{{ docmd.buildTime }}`
:::

### Año de copyright dinámico en el pie de página

En tu `docmd.config.json`, usa `\{{ docmd.buildYear }}` para garantizar que el año de copyright se mantenga actualizado automáticamente en cada despliegue:

```json
{
  "footer": {
    "copyright": "Copyright © \{{ docmd.buildYear }} Acme Technologies, Inc. Todos los derechos reservados."
  }
}
```

## Metadatos de Git y repositorio

Al ejecutarse dentro de un repositorio Git, `docmd` inspecciona los metadatos del repositorio para ofrecer variables de control de versiones:

| Variable | Alias | Valor de ejemplo | Descripción |
| :--- | :--- | :--- | :--- |
| `docmd.gitCommit` | `git.commit`, `GIT_COMMIT` | `7a9b1c2` | El SHA abreviado de 7 caracteres del commit de Git actual. |
| `docmd.gitBranch` | `git.branch`, `GIT_BRANCH` | `main` | El nombre de la rama de Git activa actualmente. |

### Mostrar información de commit en Markdown

Usa la sintaxis de variables en Markdown para hacer referencia a los datos del commit del repositorio:

```markdown
> Esta documentación se generó a partir del commit `\{{ docmd.gitCommit }}` en la rama `\{{ docmd.gitBranch }}` el \{{ docmd.buildDate }}.
```

::: callout info "Metadatos de Git en vivo" icon:git-branch
Esta página de documentación se compiló desde el commit `{{ docmd.gitCommit || 'HEAD' }}` en la rama `{{ docmd.gitBranch || 'main' }}` el {{ docmd.buildDate }}.
:::

## Variables de contexto del sitio y de la página

`docmd` expone variables contextuales que representan la configuración del proyecto y el documento que se está renderizando:

| Variable | Valor de ejemplo | Descripción |
| :--- | :--- | :--- |
| `site.title` | `docmd docs` | El título del sitio configurado en `docmd.config.json`. |
| `site.base` | `/` | La ruta URL base configurada. |
| `page.title` | `Referencia de variables integradas` | El título de la página actual (desde el frontmatter o `# Primer encabezado`). |
| `page.slug` | `variables/built-in-variables` | La ruta URL relativa o slug de la página actual sin extensiones de archivo. |
| `page.path` | `variables/built-in-variables.md` | La ruta relativa del archivo fuente Markdown de la página. |

### Contexto dinámico en el encabezado de página

```markdown
# Te damos la bienvenida a \{{ site.title }}

Estás consultando **\{{ page.title }}** (`\{{ page.slug }}`).
```

::: card "Contexto de la página actual" icon:file-text
- **Título de la página:** {{ page.title }}
- **Slug de la página:** `{{ page.slug }}`
- **Ruta del archivo de página:** `{{ page.path }}`
- **Título del sitio:** {{ site.title }}
- **Ruta base del sitio:** `{{ site.base || '/' }}`
:::

::: callout tip "Interpolación en campos de configuración" icon:lightbulb
Todas las variables integradas también están disponibles en campos de configuración como `layout.banners.top.content` y `footer.copyright`. Se resuelven durante la pasada de compilación previa al renderizado.
:::
