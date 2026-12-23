---
title: "Diagramas Mermaid"
description: "Crea diagramas de flujo, de secuencia y mapas de arquitectura usando el contenedor ::: mermaid o bloques de código GFM estándar."
type: container
---

`docmd` renderiza diagramas Mermaid de forma nativa mediante el complemento integrado `@docmd/plugin-mermaid`. Elige entre el contenedor `::: mermaid` para añadir título, alineación y controles de zoom por diagrama, o los bloques de código estándar `mermaid` para mantener una compatibilidad universal con GitHub Markdown.

## Vista previa en vivo

::: mermaid title:"Flujo de tokens OAuth2" icon:shield-check align:center zoom:true
sequenceDiagram
    autonumber
    Client->>AuthServer: POST /token
    AuthServer-->>Client: 200 OK (Access Token)
::: /mermaid

## Sintaxis

### Contenedor Mermaid

```markdown
::: mermaid title:"Canal de compilación" icon:"refresh-cw" align:center zoom:true
graph TD
    A[Markdown] --> B[Analizador]
    B --> C[Plantillas]
    C --> D[Sitio estático]
::: /mermaid
```

### Bloque de código estándar

Los bloques de código GFM estándar se renderizan de forma idéntica aplicando tus valores globales de `plugins.mermaid` y siguen siendo portables en GitHub y visores de IDE:

````markdown
```mermaid
graph LR
    A[Origen] --> B[docmd build] --> C[site/]
```
````

## Opciones y atributos

| Atributo | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `""` | Título de encabezado mostrado sobre el diagrama. |
| `icon` | `string` | `""` | Icono de Lucide o Iconify que aparece junto al título. |
| `align` | `"left" \| "center" \| "right"` | `"center"` | Alineación horizontal dentro de la columna de contenido. |
| `zoom` | `boolean` | `true` | Activa controles interactivos de desplazamiento y zoom. |
| `download` | `boolean` | `false` | Muestra un botón de descarga para guardar el SVG renderizado. |
| `theme` | `string` | Automático | Anulación del tema por diagrama (`default`, `dark`, `forest`, `neutral`). |

## Valores globales por defecto

Configura los temas claro/oscuro de Mermaid para todo el sitio y el comportamiento de división en fragmentos bajo `plugins.mermaid` en `docmd.config.json`. Los scripts de Mermaid se cargan de forma condicional solo en las páginas que contienen un diagrama.

## Relacionado

::: grids
    ::: grid
        ::: tile "Referencia del complemento Mermaid" url:"../../plugins/mermaid.md" icon:"git-branch" description:"Configuración global del complemento, fragmentos ESM y opciones de paquete sin conexión." /:::
    :::
    ::: grid
        ::: tile "Entorno interactivo" url:"./playground.md" icon:"play" description:"Ejecuta ejemplos interactivos de JS, HTML y CSS directamente en la página." /:::
    :::
:::
