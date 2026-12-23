---
title: "Árbol de archivos"
description: "Muestra árboles visuales de directorios y archivos de proyecto a partir de listas Markdown con sangría en docmd."
---

El contenedor `filetree` transforma listas Markdown con sangría estándar en estructuras visuales de proyecto con iconos de carpeta, código y documento, líneas guía de sangría, elementos destacados y comentarios alineados a la derecha.

## Sintaxis del contenedor

```markdown
::: filetree "Estructura del proyecto"
- docs/ # Raíz de la documentación
  - **index.md** # Página de inicio (destacada)
  - guides/
    - quickstart.md
    - configuration.md
  - ... # Archivos adicionales
- assets/
  - logo.svg
- docmd.config.json # Manifiesto del sitio
:::
```

## Opciones y reglas de formato

| Patrón / Opción | Resultado |
| :--- | :--- |
| `::: filetree "Título"` | Barra de encabezado opcional con título (omite el título para un árbol minimalista sin borde). |
| Barra final `/` o elementos hijos anidados | Se renderiza como carpeta con un icono de carpeta con color. |
| Extensiones de código (`.ts`, `.js`, `.json`, `.rs`, `.py`, `.yml`, `.css`, etc.) | Se renderiza con un icono específico de archivo de código. |
| `**nombre**` o `*nombre*` | Destaca la fila con el color de acento de la plantilla activa (funciona tanto en archivos como en carpetas). |
| `# comentario` | Muestra una anotación discreta alineada a la derecha de la fila. |
| `...` | Muestra una fila sutil con puntos suspensivos para indicar archivos hermanos omitidos. |

## Ejemplos en vivo

### Árbol de proyecto con título, destacados y anotaciones

::: filetree "Estructura del espacio de trabajo"
- docs/ # Fuentes Markdown
  - **index.md** # Punto de entrada
  - **content/** # Carpeta destacada
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
      - colors.md
  - ... # Páginas adicionales
- assets/
  - logo.svg
- scripts/
  - build.ts # Utilidad TypeScript
- docmd.config.json # Manifiesto de configuración
:::

### Árbol minimalista sin título

::: filetree
- src/
  - index.ts
  - **router.ts** # Punto de entrada principal
- package.json
- README.md
:::
