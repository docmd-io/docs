---
title: "Tarjetas (Cards)"
description: "Organiza la información en contenedores enmarcados y visualmente diferenciados para cuadrículas de funciones y páginas de inicio en docmd."
---

Las tarjetas encapsulan contenido relacionado dentro de un marco con borde y una cabecera opcional, aportando una jerarquía visual clara a tus páginas de documentación.

## Sintaxis del contenedor

```markdown
::: card [title:"Título de cabecera"] [icon:icon_name] # Apertura del contenedor de tarjeta
Bloque de contenido compatible con Markdown, fragmentos de código, botones y avisos...
::: /card # Etiqueta de cierre explícita
```

## Funciones y atributos admitidos

| Parámetro / propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| **Título** | `"String"` \| `title:"..."` | Título de cabecera opcional mostrado en la parte superior del marco de la tarjeta (primer parámetro posicional o `title:"..."`). |
| **Iconografía** | `icon:NAME` | Opcional. Inserta un icono [Lucide](external:https://lucide.dev/icons) junto al texto del título de cabecera. |
| **Contenido Markdown** | Texto libre | Admite cualquier elemento Markdown, bloques de código, listas, botones y contenedores anidados. |


## Ejemplos de uso

### Tarjeta destacada de función

Usa una tarjeta para enmarcar una capacidad técnica concreta con un título y un icono explícitos:

```markdown
::: card title:"Generación asíncrona" icon:zap
El motor principal utiliza un pipeline de E/S no bloqueante que compila miles de páginas en milisegundos.
::: /card
```

::: card "Generación asíncrona" icon:zap
El motor principal utiliza un pipeline de E/S no bloqueante que compila miles de páginas en milisegundos.
:::

### Tarjeta con botón de acción

Las tarjetas combinan texto, código en línea, listas y botones de acción en un panel autocontenido de llamada a la acción:

```markdown
::: card title:"Localización" icon:languages
Compila árboles de documentación traducidos desde un único `docmd.config.json` con cambio automático de idioma y búsqueda adaptada por idioma.

::: button "Guía de localización" ../../configuration/localisation/index.md /:::
::: /card
```

::: card title:"Localización" icon:languages
Compila árboles de documentación traducidos desde un único `docmd.config.json` con cambio automático de idioma y búsqueda adaptada por idioma.

::: button "Guía de localización" ../../configuration/localisation/index.md /:::
::: /card

### Diseño en varias columnas

Envuelve varias tarjetas dentro de un contenedor `grids` para lograr un diseño adaptable en varias columnas:

```markdown
::: grids
    ::: grid
        ::: card title:"Nodo primario"
        Opciones de configuración para instancias principales.
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Nodo secundario"
        Opciones de configuración para instancias réplica.
        ::: /card
    ::: /grid
::: /grids
```

::: grids
    ::: grid
        ::: card "Nodo primario"
        Opciones de configuración para instancias principales.
        ::: /card
    ::: /grid
    ::: grid
        ::: card "Nodo secundario"
        Opciones de configuración para instancias réplica.
        ::: /card
    ::: /grid
::: /grids
