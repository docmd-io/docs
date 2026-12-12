---
title: "Visor Diff"
description: "Muestra diferencias línea por línea en vista unificada o dividida desde bloques de código o archivos del proyecto."
---

El contenedor `diff` calcula diferencias línea por línea deterministas en tiempo de compilación con contadores de adiciones/eliminaciones, números de línea y un selector interactivo **Unified / Split**.

## Opciones y Atributos

| Atributo | Por defecto | Descripción |
| :--- | :--- | :--- |
| `title:"..."` | Opcional | Título en la barra superior del visor. |
| `view:unified` \| `view:split` | `unified` | Vista inicial; los lectores pueden alternar en cualquier momento. |
| `before` / `after` | Ninguno | Rutas relativas dentro de la raíz del proyecto (alias `from` / `to`). |
| ```` ```lang [Etiqueta] ```` | `Before` / `After` | Títulos de columna en modo dividido. |

## Ejemplos en Vivo

### Vista Unificada (Por Defecto)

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

### Vista Dividida (`view:split`)

::: diff title="Navigation Handler" view:split
```ts [Antes]
export function navigate(url: string) {
  window.location.href = url;
}
```
```ts [Después]
export async function navigate(url: string) {
  if (isSameProject(url)) return swapDom(url);
  window.location.assign(url);
}
```
:::

### Diff Real Desde Archivos (`before` y `after`)

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "Seguridad Confinada al Proyecto" icon:shield-check
Los diffs basados en archivos validan las rutas mediante `realpathSync` dentro de la raíz del proyecto y bloquean archivos confidenciales (`.env`, claves privadas, `.git`, `package.json` y `docmd.config.*`).
:::
