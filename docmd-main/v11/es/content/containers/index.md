---
title: "Contenedores"
description: "Directorio completo de contenedores Markdown integrados y de complementos en docmd, con reglas de sintaxis, cierre automático canónico /::: y anidamiento."
type: reference
---

`docmd` amplía el Markdown estándar con contenedores estructurados para avisos, cuadrículas, grupos de código sincronizados, diferencias, árboles de archivos, parámetros de API, paletas de colores, entornos interactivos e iconos en línea. Cada contenedor se compila en HTML semántico sin código repetitivo.

![Ilustración de bloques modulares de contenedores Markdown](/assets/images/docs/containers-blocks.webp){.size-large .align-centre}

::: callout tip "Compatibilidad con alias de VitePress y Docusaurus" icon:sparkles
Los alias de avisos habituales (`::: info`, `::: note`, `::: tip`, `::: warning`, `::: caution`, `::: danger`, `::: details`) y la sintaxis sin espacios (`:::tabs`) funcionan de serie sin tener que reescribir tu Markdown existente.
:::

## Sintaxis unificada de bloque y en línea

Los contenedores de bloque se abren con `::: <nombre>` y se cierran con `:::` o con el cierre explícito `::: /<nombre>`. Los contenedores de una sola línea con cierre automático (`button`, `tag`, `icon`, `embed`, `blogs`, y las formas de una línea de `color`, `tile`, `diff`, `playground`, `openapi`) terminan con el cierre canónico `/:::`:

```markdown
::: card "Resumen de arquitectura" icon:"cpu" # Contenedor de bloque
Admite **Markdown**, bloques de código y contenedores anidados.
::: /card

::: button "Inicio rápido" url:"/getting-started/quick-start" icon:"rocket" /:::
::: icon check color:success /:::
```

## Contenedores disponibles

| Contenedor | Palabra clave | Cierre automático | Propósito |
| :--- | :--- | :---: | :--- |
| **[Avisos](callouts.md)** | `callout` | No | Alertas semánticas (`info`, `tip`, `warning`, `danger`) |
| **[Tarjetas](cards.md)** | `card` | No | Paneles enmarcados para destacados y cuadrículas |
| **[Cuadrículas](grids.md)** | `grids`, `grid` | No | Diseños multicolumna de ajuste automático |
| **[Mosaicos de vista previa](tile.md)** | `tile` | Opcional | Tarjetas clicables con iconos o banners de portada |
| **[Blogs y artículos](blogs.md)** | `blogs`, `articles` | Sí | Cuadrículas y listas de artículos filtrables y paginadas |
| **[Pestañas](tabs.md)** | `tabs`, `tab` | No | Paneles de contenido intercambiables con sincronización entre páginas |
| **[Grupos de código](code-group.md)** | `code-group` | No | Pestañas de código sincronizadas para varios lenguajes y gestores de paquetes |
| **[Visor de diferencias](diff.md)** | `diff` | Modo archivo | Diferencias unificadas y divididas desde código en línea o archivos del proyecto |
| **[Árbol de archivos](filetree.md)** | `filetree` | No | Árboles visuales de directorios con destacados y comentarios |
| **[Parámetros y campos](param.md)** | `param`, `field` | No | Definiciones de parámetros de API, CLI y configuración con etiquetas de tipo |
| **[Bloques de color](colors.md)** | `colors`, `color` | Una línea | Tarjetas de paleta con contraste automático WCAG y píldoras con copia en un clic |
| **[Pasos](steps.md)** | `steps`, `step` | No | Líneas de tiempo numeradas para flujos de trabajo con enlaces permanentes |
| **[Desplegables y acordeones](collapsible.md)** | `collapsible`, `accordion-group` | No | Paneles desplegables y pilas de acordeones exclusivos |
| **[Entorno interactivo](playground.md)** | `playground` | Modo archivo | Entorno aislado interactivo para ejecutar JS, HTML y CSS |
| **[Diagramas Mermaid](mermaid.md)** | `mermaid` | No | Diagramas de flujo y de secuencia con controles de zoom |
| **[Secciones hero](hero.md)** | `hero`, `slide` | No | Encabezados divididos y carruseles deslizables para páginas de inicio |
| **[Registros de cambios](changelogs.md)** | `changelog`, `log` | No | Historiales de versiones en formato de línea de tiempo |
| **[Botones](buttons.md)** | `button` | Sí | Enlaces de navegación internos o externos destacados |
| **[Etiquetas](tags.md)** | `tag` | Sí | Insignias de versión, estado o enlaces con color |
| **[Iconos](icons.md)** | `icon` | Sí | Iconos SVG de Lucide o Iconify en línea o independientes |
| **[Información emergente](tooltip.md)** | `tip`, `tooltip` | En línea | Definiciones de términos al pasar el cursor y envoltorios de bloque |
| **[Incrustaciones de URL](embed.md)** | `embed` | Sí | Incrustaciones de video y multimedia sin latencia mediante `embed-lite` |
| **[OpenAPI](../../plugins/openapi.md)** | `openapi` | Modo archivo | Referencia interactiva de OpenAPI 3.x y consola de pruebas |
| **[Hilos](../../plugins/threads.md)** | `threads` | No | Conversaciones de revisión en línea en servidor en vivo (`docmd serve`) |

## Reglas de análisis de atributos

Los encabezados de los contenedores aceptan cadenas posicionales entre comillas, atributos nombrados `clave:valor` o `clave="valor"` y comentarios finales con `#`:

- **Atajo posicional**: las cadenas entre comillas se asignan automáticamente al campo principal (como `title` o `url`).
- **Valores nombrados**: `title:"..."`, `url:"..."`, `icon:"..."`, `color:#...` pueden aparecer en cualquier orden.
- **Comentarios en línea**: el texto después de `#` en la línea de apertura o cierre se elimina antes del renderizado.

## Anidamiento y cierres explícitos

Al anidar contenedores unos dentro de otros, usa cierres explícitos con nombre (`::: /callout`, `::: /card`) para mantener claro el límite de cada bloque:

```markdown
::: card "Canal de compilación asíncrono" icon:"cpu"
    ::: callout info "Caché incremental"
    Las páginas sin cambios omiten la recompilación mediante `.docmd/`.
    ::: /callout
    ::: button "Explorar motores" url:"../../engines/index.md" icon:"arrow-right" /:::
::: /card
```

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenedores anidados" url:"./nested-containers.md" icon:"layers" description:"Patrones de composición y pautas de anidamiento." /:::
    :::
    ::: grid
        ::: tile "Componentes MDX" url:"../mdx.md" icon:"component" description:"Usa sintaxis JSX para las mismas primitivas de contenedores." /:::
    :::
:::
