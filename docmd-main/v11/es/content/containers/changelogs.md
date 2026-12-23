---
title: "Historiales de cambios (Changelogs)"
description: "Renderiza historiales de versiones estructurados en línea temporal y registros de lanzamientos con enlaces permanentes automáticos."
type: container
---

El contenedor `changelog` da formato a los historiales de versiones como una línea temporal vertical con insignias de versión, enlaces permanentes automáticos `#changelog-<slug>` y soporte completo de Markdown dentro de cada lanzamiento.

## Vista previa en vivo

::: changelog
::: log "v2.0.0 (2026-03-15)"
**Lanzamiento principal**

El pipeline de compilación ahora incluye caché incremental y hooks de plugins tipados.

- Se añadió enrutador SPA para transiciones instantáneas entre páginas.
- Se incorporaron los SDK tipados `definePlugin()` y `defineTemplate()`.

::: callout tip "Velocidad de compilación"
El tiempo de compilación en frío se redujo un 40 % en espacios de trabajo multiproyecto.
:::
::: /log

::: log "v1.5.1 (2025-12-10)"
**Parche de seguridad**

- Se reforzó el saneamiento de URLs relativas en atributos Markdown.
- Se actualizaron las dependencias del parser.
::: /log

::: log "v1.0.0 (2024-05-01)"
Primer lanzamiento público.
::: /log
::: /changelog

## Sintaxis

```markdown
::: changelog
::: log "v2.0.0 (2026-03-15)"
Detalles del lanzamiento, listas con viñetas, bloques de código o avisos.
::: /log

::: log "v1.5.1 (2025-12-10)"
Resumen del parche.
::: /log
::: /changelog
```

## Opciones y atributos

| Elemento | Sintaxis | Descripción |
| :--- | :--- | :--- |
| Contenedor exterior | `::: changelog` ... `::: /changelog` | Envuelve la línea temporal completa de lanzamientos. |
| Entrada de lanzamiento | `::: log "Versión (Fecha)"` ... `::: /log` | Renderiza una insignia en la línea temporal con un enlace permanente automático `#changelog-<slug>`. |
| Marcador heredado | `== v1.0.0 (2024-05-01)` | Compatible hacia atrás con documentación más antigua. |

## Ejemplos

### Sintaxis de separador heredada

```markdown
::: changelog
== v1.0.0 (2024-05-01)
Primer lanzamiento público.
::: /changelog
```

## Relacionado

::: grids
    ::: grid
        ::: tile "Notas de la versión (v0.11.0)" url:"../../release-notes/0-11-0.md" icon:"package-check" description:"Consulta las últimas notas de la versión de docmd." /:::
    :::
    ::: grid
        ::: tile "Contenedor de pasos" url:"./steps.md" icon:"list-ordered" description:"Crea guías secuenciales numeradas con enlaces permanentes de ancla." /:::
    :::
:::
