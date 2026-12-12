---
title: "Árbol de Archivos (Filetree)"
description: "Representa estructuras de directorios y archivos a partir de listas Markdown con sangría en docmd."
---

El contenedor `filetree` convierte listas Markdown con sangría en árboles visuales con iconos de carpetas y archivos, guías de nivel, entradas resaltadas y comentarios alineados a la derecha.

## Sintaxis

```markdown
::: filetree "Estructura del proyecto"
- docs/ # Raíz de documentación
  - **index.md** # Página principal (resaltada)
  - guides/
    - quickstart.md
    - configuration.md
  - ... # Archivos adicionales
- assets/
  - logo.svg
- docmd.config.json # Configuración
:::
```

## Ejemplo en vivo

::: filetree "Estructura de Workspace"
- docs/ # Archivos Markdown
  - **index.md** # Punto de entrada
  - content/
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
  - ... # Más páginas
- assets/
  - logo.svg
- docmd.config.json # Manifiesto de configuración
:::
