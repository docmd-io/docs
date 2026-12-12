---
title: "Árbol de Archivos"
description: "Muestra estructuras visuales de carpetas y archivos a partir de listas Markdown sangradas en docmd."
---

El contenedor `filetree` transforma listas Markdown sangradas en árboles visuales de proyecto con iconos de carpeta, código y archivo, líneas guía, elementos destacados y comentarios alineados a la derecha.

## Reglas de Formato

| Patrón / Opción | Resultado |
| :--- | :--- |
| `::: filetree "Título"` | Barra superior opcional (omite el título para un árbol minimalista). |
| `/` final o elementos hijos | Se muestra como carpeta con icono de directorio. |
| Extensiones de código (`.ts`, `.js`, `.json`, `.rs`, `.py`, `.css`) | Usan automáticamente un icono de archivo de código. |
| `**nombre**` o `*nombre*` | Resalta la fila con el color de acento de la plantilla. |
| `# comentario` | Añade una nota atenuada alineada a la derecha. |
| `...` | Fila de elipsis para archivos omitidos. |

## Ejemplos en Vivo

### Árbol con Título y Comentarios

::: filetree "Estructura del Workspace"
- docs/ # Fuentes Markdown
  - **index.md** # Página inicial
  - **content/** # Carpeta destacada
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
      - colors.md
  - ... # Más páginas
- assets/
  - logo.svg
- scripts/
  - build.ts # Script TypeScript
- docmd.config.json # Configuración
:::

### Árbol Minimalista sin Título

::: filetree
- src/
  - index.ts
  - **router.ts** # Punto de entrada
- package.json
- README.md
:::
