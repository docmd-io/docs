---
title: "Grupos de Código"
description: "Agrupa bloques de código en pestañas sincronizadas independientes del lenguaje que recuerdan la preferencia entre páginas en docmd."
---

El contenedor `code-group` convierte bloques de código estándar en pestañas limpias sincronizadas en la página actual y entre páginas mediante `localStorage`. Al comparar etiquetas normalizadas, funciona con cualquier lenguaje, gestor de paquetes o sistema operativo.

## Sintaxis

````markdown
::: code-group [group:"sync-key"] [no-sync]
```bash [npm]
npm install @docmd/core
```
```bash [pnpm]
pnpm add @docmd/core
```
```python [Python]
pip install docmd-sdk
```
:::
````

## Atributos

| Atributo / Sintaxis | Descripción |
| :--- | :--- |
| ```` ```lang [Etiqueta] ```` | Define la etiqueta de la pestaña entre corchetes. |
| ```` ```lang title="Etiqueta" ```` | Etiqueta alternativa mediante el atributo `title`. |
| ```` ```lang ```` | Mapea lenguajes comunes automáticamente (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`). |
| `group:"key"` | Clave opcional de sincronización por grupo. |
| `no-sync` o `sync:false` | Desactiva la sincronización para un grupo concreto. |

## Ejemplo en vivo

::: code-group group:"install"
```bash [npm]
npm install @docmd/core
```
```bash [pnpm]
pnpm add @docmd/core
```
```bash [yarn]
yarn add @docmd/core
```
:::

::: code-group group:"install"
```bash [npm]
npx docmd dev
```
```bash [pnpm]
pnpm exec docmd dev
```
```bash [yarn]
yarn docmd dev
```
:::

::: callout tip "¿Necesitas Markdown completo dentro de pestañas?" icon:layers
Usa [`::: tabs`](./tabs.md) con `::: tabs sync` o `::: tabs group:"nombre"` cuando las pestañas incluyan texto, imágenes o contenedores anidados.
:::
