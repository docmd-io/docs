---
title: "Visor Diff"
description: "Muestra diferencias línea a línea en vista unificada o dividida desde bloques de código o archivos del proyecto en docmd."
---

El contenedor `diff` calcula un diff determinista línea a línea en tiempo de compilación y lo muestra con contadores `+`/`-`, números de línea y un selector interactivo **Unified / Split**.

## Sintaxis

### Bloques de código en línea

````markdown
::: diff title="docmd.config.json" [view:split]
```json [Antes]
{ "theme": { "name": "sky" } }
```
```json [Después]
{ "template": "default", "theme": { "palette": "ocean" } }
```
:::
````

### Diff basado en archivos

```markdown
::: diff before="./examples/v10.config.json" after="./examples/v11.config.json" title="Migración de configuración" /:::
```

## Atributos

| Atributo | Descripción |
| :--- | :--- |
| `title:"..."` | Título opcional en la cabecera del visor. |
| `before` / `after` | Rutas relativas dentro de la raíz del proyecto (alias: `from` / `to`). |
| `view:unified` \| `view:split` | Vista inicial (`unified` por defecto). |

## Ejemplo en vivo

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "Mi Documentación",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "Mi Documentación",
  "template": "default",
  "theme": {
    "palette": "ocean",
    "appearance": "light"
  }
}
```
:::

::: callout info "Seguridad de rutas del proyecto" icon:shield-check
Los diffs basados en archivos validan `before` y `after` estrictamente contra la raíz del proyecto con `realpathSync` y bloquean archivos sensibles (`.env`, claves privadas, `.git`, `package.json` y `docmd.config.*`).
:::
