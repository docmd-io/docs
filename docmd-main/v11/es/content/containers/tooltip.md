---
title: "Información emergente"
description: "Muestra descripciones emergentes al pasar el cursor y explicaciones clicables de términos en Markdown mediante los contenedores ::: tip y ::: tooltip en docmd."
---

El contenedor `::: tip` (también disponible como `::: tooltip`) renderiza descripciones emergentes interactivas y explicaciones de términos en línea dentro de un párrafo o alrededor de elementos de bloque.

## Sintaxis del contenedor

```markdown
# Información emergente en línea
::: tip "Explicación al pasar el cursor" [term:"Texto del término mostrado"] [url:"url_destino"] ::: /tip

# Información emergente a nivel de bloque
::: tip "Explicación al pasar el cursor" [url:"url_destino"]
Contenido incluido dentro del bloque del contenedor...
::: /tip
```

## Funciones y atributos compatibles

| Parámetro / Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| **Explicación emergente** | `"String"` | Texto principal mostrado dentro del globo flotante al pasar el cursor (primer parámetro posicional o `text:"..."`). |
| **Término mostrado** | `term:"String"` | Cadena de texto renderizada en el cuerpo del documento. Si se omite, se usa el texto de la explicación emergente. |
| **URL de enlace destino** | `url:URL` | Convierte el elemento en un hipervínculo interactivo. Admite `external:https://...` para abrir en una nueva pestaña. |
| **Alias** | `::: tip`, `::: tooltip` | Ambos nombres de contenedor se comportan de forma idéntica en modo en línea y en bloque. |

## Ejemplos de uso

### Información emergente de término en línea

Muestra explicaciones flotantes en línea para términos técnicos o funciones destacadas:

```markdown
`docmd` tiene un diseño ::: tip "No requiere configuración de compilación" term:"sin configuración" ::: /tip.
```

`docmd` tiene un diseño ::: tip "No requiere configuración de compilación" term:"sin configuración" ::: /tip.

### Información emergente con enlace de destino

Añade `url:` para que el término mostrado sea clicable mientras muestra la vista previa al pasar el cursor:

```markdown
Descubre más sobre la ::: tip "Motor de compilación estática sin configuración" term:"arquitectura de docmd" url:"external:https://github.com/docmd-io/docmd" ::: /tip en nuestro repositorio.
```

Descubre más sobre la ::: tip "Motor de compilación estática sin configuración" term:"arquitectura de docmd" url:"external:https://github.com/docmd-io/docmd" ::: /tip en nuestro repositorio.

### Contenedor emergente a nivel de bloque

Envuelve texto multilínea o encabezados dentro de contenedores emergentes de bloque:

```markdown
::: tip "Entorno interactivo de diagramas"
Pasa el cursor sobre este bloque para ver la explicación contextual del contenedor.
::: /tip
```

::: tip "Entorno interactivo de diagramas"
Pasa el cursor sobre este bloque para ver la explicación contextual del contenedor.
::: /tip
