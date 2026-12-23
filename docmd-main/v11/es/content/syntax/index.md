---
title: "Sintaxis Markdown"
description: "Elementos estándar de CommonMark y GitHub Flavored Markdown compatibles de forma nativa en docmd, incluido el visor lightbox interactivo de tablas."
type: reference
---

`docmd` analiza de serie CommonMark y GitHub Flavored Markdown (GFM). Cada elemento de formato se compila en HTML limpio y semántico que se visualiza con coherencia en todas las plantillas y se extrae de forma fiable en `llms.txt`.

## Elementos tipográficos

| Estilo | Sintaxis | Resultado |
| :--- | :--- | :--- |
| Negrita | `**texto en negrita**` | **texto en negrita** |
| Cursiva | `*texto en cursiva*` | *texto en cursiva* |
| Tachado | `~~eliminado~~` | ~~eliminado~~ |
| Código en línea | `` `docmd build` `` | `docmd build` |
| Tecla de teclado | `<kbd>⌘</kbd> + <kbd>K</kbd>` | <kbd>⌘</kbd> + <kbd>K</kbd> |

## Jerarquía de encabezados

El campo `title` del frontmatter renderiza el `H1` de la página. Comienza las secciones del documento en `##` (`H2`) y anida subsecciones bajo `###` (`H3`). Los encabezados de `H2` a `H4` rellenan automáticamente la tabla de contenidos de la derecha.

```markdown
## Sección principal

### Subsección

#### Detalle de apoyo
```

Mantén los encabezados simples y descriptivos, sin fragmentos de código incrustados, para que la tabla de contenidos sea fácil de recorrer.

## Listas

Las listas ordenadas y desordenadas estándar admiten anidamiento y bloques de código incrustados:

```markdown
- Primer elemento
  - Detalle anidado
- Segundo elemento

1. Ejecuta `docmd build`
2. Verifica con `docmd doctor`
```

## Citas en bloque

Antepón `>` a las líneas para citas o notas editoriales breves:

> La documentación es más fácil de mantener cuando vive junto al código que describe.

Para avisos estructurados (`info`, `tip`, `warning`, `danger`), usa el [contenedor de avisos](../containers/callouts.md).

## Tablas

Las tablas GFM con barras verticales admiten alineación a la izquierda (`:---`), centrada (`:---:`) y a la derecha (`---:`):

```markdown
| Motor | Entorno de ejecución | Por defecto |
| :--- | :--- | :---: |
| `js` | Módulos nativos de Node.js | Sí |
| `rust` | Binario nativo NAPI-RS | No |
| `python` | Worker Python 3.8+ | No |
```

### Visor lightbox interactivo para tablas

Las tablas anchas se envuelven automáticamente en un contenedor con desplazamiento horizontal y muestran un botón para expandirlas. Al pulsar ese botón, la tabla se abre en un modal a pantalla completa para que los lectores puedan revisar matrices densas sin estrechez horizontal.

## Integración de HTML sin procesar

Los bloques HTML estándar se renderizan directamente dentro de Markdown por defecto (`security.html: "allow"`). Puedes restringir o eliminar el HTML sin procesar en todo el sitio desde la [configuración de seguridad](../../configuration/security.md).

## Relacionado

::: grids
    ::: grid
        ::: tile "Bloques de código" url:"./code.md" icon:"code" description:"Resaltado de sintaxis, títulos y botones de copia." /:::
    :::
    ::: grid
        ::: tile "Imágenes" url:"./images.md" icon:"image" description:"Tamaño, alineación, sombras, galerías y zoom lightbox." /:::
    :::
    ::: grid
        ::: tile "Enlaces" url:"./linking.md" icon:"link" description:"Normalización de URL, anclajes de sección y prefijos external: y raw:." /:::
    :::
    ::: grid
        ::: tile "Formato avanzado" url:"./advanced.md" icon:"sparkles" description:"Listas de tareas, atributos de elementos, notas al pie y abreviaturas." /:::
    :::
:::
