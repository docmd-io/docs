---
title: "Sintaxis Markdown avanzada"
description: "Usa listas de tareas, códigos cortos de emojis, atributos personalizados de elementos, notas al pie, listas de definiciones y abreviaturas globales en docmd."
type: reference
---

Más allá de CommonMark y las tablas, `docmd` habilita extensiones de GitHub Flavored Markdown y bloques seguros de atributos de elementos para enriquecer la escritura técnica sin recurrir a HTML sin procesar.

## Listas de tareas

Lleva el seguimiento de listas de verificación y pasos de migración con `[ ]` y `[x]`:

```markdown
- [x] Ejecutar `docmd build`
- [x] Verificar la salida con `docmd doctor`
- [ ] Publicar el directorio estático `site/`
```

- [x] Ejecutar `docmd build`
- [x] Verificar la salida con `docmd doctor`
- [ ] Publicar el directorio estático `site/`

## Códigos cortos de emojis en línea

Los códigos cortos de emojis estándar se renderizan en línea dentro del texto:

```markdown
Publicando documentación rápida :rocket: sin sobrecarga en tiempo de ejecución :sparkles:
```

Publicando documentación rápida :rocket: sin sobrecarga en tiempo de ejecución :sparkles:

Para iconografía nítida de interfaz que hereda el color y el tamaño del texto, prefiere el [contenedor de iconos](../containers/icons.md).

## Atributos personalizados de elementos

Asocia identificadores, clases de utilidad o atributos de accesibilidad a encabezados, imágenes y enlaces usando la notación `{ }`. Por seguridad, `docmd` permite los atributos `id`, `class`, `target`, `rel`, `title`, `alt`, `width`, `height`, `loading`, `decoding`, `data-*` y `aria-*`.

### Identificadores de elementos

Asigna un ID de anclaje explícito a cualquier encabezado:

```markdown
## Pruebas de rendimiento {#benchmarks-2026}
```

### Clases de utilidad CSS

Aplica clases de estilo directamente en Markdown:

```markdown
![Diagrama centrado](/assets/diagram.webp){.size-medium .align-centre}
```

### Enlaces con estilo de botón

Da estilo de botón a cualquier enlace Markdown estándar con `.docmd-button`:

```markdown
[Descargar última versión](#download){.docmd-button}
```

## Notas al pie

Añade citas o aclaraciones en cualquier punto del texto; `docmd` las recopila y numera automáticamente al final de la página:

```markdown
El canal de compilación guarda huellas incrementales en `.docmd/`.[^1]

[^1]: Elimina `.docmd/` o pasa `--no-cache` para forzar una recompilación completa desde cero.
```

El canal de compilación guarda huellas incrementales en `.docmd/`.[^1]

[^1]: Elimina `.docmd/` o pasa `--no-cache` para forzar una recompilación completa desde cero.

## Listas de definiciones

Da formato a glosarios y explicaciones breves de propiedades con una línea de definición precedida por dos puntos:

```markdown
Frontmatter
: Metadatos YAML declarados entre líneas `---` al inicio de un archivo Markdown.

Espacio de trabajo
: Configuración raíz multiproyecto que compila varios sitios en una sola carpeta de salida.
```

Frontmatter
: Metadatos YAML declarados entre líneas `---` al inicio de un archivo Markdown.

Espacio de trabajo
: Configuración raíz multiproyecto que compila varios sitios en una sola carpeta de salida.

## Abreviaturas globales

Define una abreviatura una sola vez en cualquier lugar de la página; cada aparición renderizará un `<abbr>` accesible con descripción emergente:

```markdown
*[SPA]: Single Page Application
El enrutador de docmd ofrece una experiencia de lectura SPA sobre HTML estático.
```

*[SPA]: Single Page Application
El enrutador de docmd ofrece una experiencia de lectura SPA sobre HTML estático.

## Relacionado

::: grids
    ::: grid
        ::: tile "Directorio de contenedores" url:"../containers/index.md" icon:"blocks" description:"Explora todos los contenedores Markdown estructurados integrados." /:::
    :::
    ::: grid
        ::: tile "Componentes MDX" url:"../mdx.md" icon:"component" description:"Escribe componentes JSX y expresiones aisladas dentro de archivos .md y .mdx." /:::
    :::
:::
