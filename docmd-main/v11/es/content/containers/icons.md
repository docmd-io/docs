---
title: "Iconos"
description: "Inserta iconos SVG de Lucide e Iconify en línea o independientes que se ajustan al tamaño del texto, con color, tamaño y enlaces opcionales."
---

El contenedor `icon` renderiza iconos SVG nítidos directamente dentro de párrafos, encabezados, tablas, listas, callouts y banners. Los iconos heredan automáticamente el tamaño (`1em`) y color del texto circundante salvo que se indique lo contrario.

## Sintaxis del Contenedor

```markdown
::: icon <nombre> [color:VALOR] [size:VALOR] [url:[external:]dirección] [title:"Etiqueta"] [stroke:NÚMERO] /:::
```

Cuando se escribe en su propia línea, el cierre `:::` es opcional. Cuando se usa en línea dentro de una frase o tabla, ciérralo con `/:::` (o `::: /icon`).

## Características y Atributos Soportados

| Parámetro / Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| **Nombre del icono** | `name` \| `icon:NOMBRE` | Cualquier icono integrado de [Lucide](external:https://lucide.dev/icons) (p. ej. `rocket`, `check`, `github`) o `iconify:prefijo:nombre` cuando `@docmd/plugin-iconify` está activo. |
| **Color** | `color:VALOR` | Valor semántico (`success`, `warning`, `danger`, `error`, `info`, `primary`, `muted`) o cualquier color CSS seguro (hex, `rgb()`, `hsl()`, `oklch()`, `var()`). |
| **Tamaño** | `size:VALOR` | Preajuste (`xs`, `sm`, `md`, `lg`, `xl`) o longitud CSS explícita (`1.2em`, `18px`, `1.5rem`). Por defecto es `1em`. |
| **URL de enlace** | `url:URL` | Convierte el icono en un enlace. Usa el prefijo `external:` para abrirlo en una nueva pestaña. |
| **Etiqueta accesible** | `title:"..."` | Añade `role="img"`, `aria-label` y `title`. Los iconos decorativos sin `title` se renderizan con `aria-hidden="true"`. |
| **Grosor de trazo** | `stroke:NÚMERO` | Grosor de trazo SVG opcional para iconos Lucide (por defecto `2`). |

## Ejemplos de Uso

### Iconos en Línea en Texto

```markdown
Estado de compilación: ::: icon check-circle color:success /::: Correcto, ::: icon alert-triangle color:warning /::: 2 avisos, ::: icon x-circle color:danger /::: 0 errores.
```

Estado de compilación: ::: icon check-circle color:success /::: Correcto, ::: icon alert-triangle color:warning /::: 2 avisos, ::: icon x-circle color:danger /::: 0 errores.

### Iconos de Estado en Tablas

```markdown
| Capacidad | Estado |
| :--- | :---: |
| Salida HTML estática | ::: icon check color:success /::: Compatible |
| Migración parcial | ::: icon alert-triangle color:warning /::: Manual |
| Dependencia de framework | ::: icon x color:danger /::: Ninguna |
```

| Capacidad | Estado |
| :--- | :---: |
| Salida HTML estática | ::: icon check color:success /::: Compatible |
| Migración parcial | ::: icon alert-triangle color:warning /::: Manual |
| Dependencia de framework | ::: icon x color:danger /::: Ninguna |

### Tamaños y Colores Personalizados

```markdown
::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::
```

::: icon sparkles color:primary size:sm /::: ::: icon sparkles color:#8b5cf6 size:md /::: ::: icon sparkles color:#f59e0b size:lg /::: ::: icon sparkles color:#10b981 size:xl /:::

### Iconos con Enlace

```markdown
Explora el repositorio ::: icon github url:external:https://github.com/docmd-io/docmd title:"docmd en GitHub" /::: o revisa la instalación ::: icon book-open url:/getting-started/installation title:"Instalación" /:::.
```

Explora el repositorio ::: icon github url:external:https://github.com/docmd-io/docmd title:"docmd en GitHub" /::: o revisa la instalación ::: icon book-open url:/getting-started/installation title:"Instalación" /:::.
