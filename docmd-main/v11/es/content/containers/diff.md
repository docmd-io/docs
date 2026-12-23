---
title: "Visor de diferencias"
description: "Renderiza diferencias línea por línea en vista unificada y en paralelo a partir de bloques de código en línea o archivos del proyecto con cambio interactivo de vista."
type: container
---

El contenedor `diff` calcula diferencias deterministas línea por línea en tiempo de compilación y muestra contadores de líneas añadidas y eliminadas, números de línea y un selector en el cliente entre **Unified** y **Split**.

## Vista previa en vivo

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "My Docs",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "My Docs",
  "template": "default",
  "theme": {
    "palette": "indigo",
    "appearance": "system"
  }
}
```
:::

## Sintaxis

### Bloques de código en línea

Coloca dos bloques de código dentro de `::: diff` (el primero es **Antes** y el segundo es **Después**):

````markdown
::: diff title="docmd.config.json" view:unified
```json [Antes]
{ "theme": { "name": "sky" } }
```
```json [Después]
{ "template": "default", "theme": { "palette": "indigo" } }
```
:::
````

### Diferencias basadas en archivos

Compara dos archivos dentro de la raíz de tu proyecto usando `before` y `after` (alias `from` y `to`) con el cierre automático canónico `/:::`:

```markdown
::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="Migración de configuración de tema" /:::
```

## Opciones y atributos

| Atributo | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `title:"..."` | Opcional | Título del encabezado que se muestra en la barra superior (también admite cadena posicional entre comillas). |
| `view:unified` \| `view:split` | `unified` | Define el modo de vista inicial; los lectores pueden cambiarlo de forma interactiva. |
| `before` / `after` | Ninguno | Rutas relativas dentro de la raíz del proyecto para comparar archivos (alias `from` / `to`). |
| `beforeLabel` / `afterLabel` | `Before` / `After` | Etiquetas personalizadas para cada panel (o especifica `[Etiqueta]` en los bloques de código en línea). |

## Ejemplos

### Vista dividida en paralelo

::: diff title="Manejador de navegación" view:split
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

### Diferencias basadas en archivos

Esta comparación lee dos archivos JSON reales directamente del repositorio en tiempo de compilación:

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "Aislamiento de seguridad en la raíz del proyecto" icon:shield-check
Las diferencias basadas en archivos resuelven enlaces simbólicos con `realpathSync` respecto a la raíz del proyecto y bloquean archivos sensibles (`.env`, claves privadas, `.git`, `package.json` y `docmd.config.*`).
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Grupos de código" url:"./code-group.md" icon:"folder-code" description:"Muestra bloques de código multilenguaje sincronizados en pestañas." /:::
    :::
    ::: grid
        ::: tile "Bloques de código" url:"../syntax/code.md" icon:"code" description:"Resaltado de sintaxis estándar y títulos en bloques de código." /:::
    :::
:::
