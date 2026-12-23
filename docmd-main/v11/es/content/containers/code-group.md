---
title: "Grupos de código"
description: "Agrupa bloques de código en pestañas sincronizadas independientes del lenguaje que recuerdan las preferencias del lector entre páginas en docmd."
---

El contenedor `code-group` convierte bloques de código estándar en fragmentos con pestañas que se mantienen sincronizados en toda la página actual y al navegar entre páginas mediante `localStorage`. A diferencia de los componentes limitados a gestores de paquetes, `code-group` empareja etiquetas de pestañas normalizadas, por lo que funciona con cualquier lenguaje, entorno de ejecución, CLI o sistema operativo.

## Sintaxis del contenedor

````markdown
::: code-group [group:"sync-key"] [no-sync]
```bash [npm]
npm install @docmd/core
```
```bash [pnpm]
pnpm add @docmd/core
```
```python title="SDK de Python"
pip install docmd-sdk
```
:::
````

## Opciones y atributos

| Opción / Sintaxis | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| ```` ```lang [Etiqueta] ```` | Nombre del lenguaje | Define la etiqueta de la pestaña usando notación entre corchetes (se elimina antes del resaltado de sintaxis). |
| ```` ```lang title="Etiqueta" ```` | Nombre del lenguaje | Define la etiqueta de la pestaña usando el atributo estándar `title` del bloque de código. |
| ```` ```lang ```` | Mapeo automático | Convierte automáticamente abreviaturas comunes (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`, `sh` -> `Shell`). |
| `group:"key"` | `"default"` | Canal de sincronización con nombre. Los grupos que comparten una clave cambian juntos y persisten en `localStorage`. |
| `no-sync` / `sync:false` | Sincronizado | Mantiene un grupo de código específico independiente para que hacer clic en sus pestañas nunca afecte a otros bloques. |

## Ejemplos en vivo

### Pestañas sincronizadas de gestores de paquetes

Cambia de pestaña en el primer bloque y observa cómo el segundo bloque se actualiza de inmediato sin desplazarse:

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
```bash [bun]
bun add @docmd/core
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
```bash [bun]
bunx docmd dev
```
:::

### Pestañas de SDK multilenguaje

::: code-group group:"sdk"
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
```python
import requests
res = requests.get("https://api.example.com/v1/docs")
```
```rust title="Rust (reqwest)"
let res = reqwest::get("https://api.example.com/v1/docs").await?;
```
```go
resp, err := http.Get("https://api.example.com/v1/docs")
```
:::

### Bloque independiente no sincronizado

Este bloque usa `no-sync`, por lo que alternar entre `Linux` y `macOS` no cambia ningún otro grupo de pestañas de la página:

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::

::: callout tip "¿Necesitas Markdown enriquecido dentro de pestañas?" icon:layers
Usa [`::: tabs`](./tabs.md) con `::: tabs sync` o `::: tabs group:"name"` cuando los paneles de pestañas necesiten texto, imágenes, tablas o contenedores anidados en lugar de solo bloques de código.
:::
