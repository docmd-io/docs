---
title: "Grupos de Código"
description: "Agrupa bloques de código en pestañas sincronizadas e independientes del lenguaje en docmd."
---

El contenedor `code-group` convierte bloques de código estándar en pestañas sincronizadas que recuerdan la preferencia del lector entre páginas mediante `localStorage`. Funciona para cualquier lenguaje, CLI, gestor de paquetes o sistema operativo.

## Opciones y Atributos

| Opción / Sintaxis | Por defecto | Descripción |
| :--- | :--- | :--- |
| ```` ```lang [Etiqueta] ```` | Nombre del lenguaje | Define la etiqueta entre corchetes (eliminada antes del resaltado). |
| ```` ```lang title="Etiqueta" ```` | Nombre del lenguaje | Etiqueta alternativa mediante el atributo `title`. |
| ```` ```lang ```` | Automático | Asigna nombres legibles (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`). |
| `group:"clave"` | `"default"` | Canal de sincronización compartido entre varios bloques. |
| `no-sync` / `sync:false` | Sincronizado | Mantiene el bloque independiente del resto de la página. |

## Ejemplos en Vivo

### Pestañas Sincronizadas de Gestor de Paquetes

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

### SDK Multilenguaje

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

### Bloque Independiente (`no-sync`)

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::
