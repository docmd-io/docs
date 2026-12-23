---
title: "Secciones hero"
description: "Crea encabezados para páginas de inicio con paneles divididos de texto y multimedia, efectos de resplandor ambiental y carruseles deslizables directamente en Markdown."
type: container
---

El contenedor `hero` renderiza encabezados a ancho completo para páginas de inicio con diseños divididos de texto y contenido multimedia, resplandor radial de fondo y carruseles de varias diapositivas sin escribir diseños HTML manuales.

## Vista previa en vivo

::: hero layout:split glow:true
<p style="font-size:2rem;font-weight:750;line-height:1.15;margin:0 0 0.5rem;">docmd</p>

Compilador Markdown isomórfico. Documentación para humanos y agentes de IA.

::: button "Inicio rápido" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero

## Sintaxis

```markdown
::: hero layout:slider glow:true
::: slide
# Compilaciones estáticas rápidas
Compila Markdown a HTML estático, búsqueda sin conexión y salidas para IA con un solo comando.
::: /slide

::: slide
# Conocimiento listo para IA
Genera llms.txt, grafos de conceptos OKF y un servidor MCP local de forma automática.
::: /slide
::: /hero
```

## Opciones y atributos

| Atributo | Valores | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `layout` | `split` \| `slider` | Centrado por defecto | `split` divide texto y multimedia con `== side`; `slider` crea un carrusel con ajuste de desplazamiento. |
| `glow` | `true` \| `false` | `false` | Añade un sutil resplandor radial con el color de acento detrás del contenedor hero. |
| `::: slide` | Subcontenedor | - | Envuelve cada diapositiva del carrusel dentro de `layout:slider` (también se admite `== slide` por compatibilidad). |
| `== side` | Separador | - | Separa el texto principal (izquierda) del contenido multimedia (derecha) dentro de `layout:split`. |

## Ejemplos

### Encabezado con diseño dividido

```markdown
::: hero layout:split glow:true
# docmd
Documentación para humanos y agentes de IA.

::: button "Inicio rápido" url:"../../getting-started/quick-start.md" icon:"rocket" /:::

== side
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: /hero
```

### Carrusel de varias diapositivas

::: hero layout:slider
::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">Motor principal isomórfico</p>

Compila de forma estática al construir el sitio y se ejecuta en el cliente para vistas previas instantáneas.
::: /slide

::: slide
<p style="font-size:1.75rem;font-weight:750;line-height:1.2;margin:0 0 0.45rem;">Generación de contexto para IA</p>

Emite archivos `llms.txt` estructurados y paquetes Open Knowledge Format en cada compilación.
::: /slide
::: /hero

::: callout tip "Orden de apilamiento en móviles" icon:lightbulb
Coloca las llamadas a la acción principales (`::: button`) antes de `== side` para que el texto y los botones aparezcan encima de las imágenes o videos en pantallas estrechas.
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Diseño de página de inicio" url:"../../layouts/landing.md" icon:"layout-dashboard" description:"Combina secciones hero con páginas de inicio de ancho completo." /:::
    :::
    ::: grid
        ::: tile "Mosaicos de vista previa" url:"./tile.md" icon:"layout-grid" description:"Acompaña un encabezado hero con mosaicos de funciones clicables." /:::
    :::
:::
