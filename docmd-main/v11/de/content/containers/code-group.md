---
title: "Code-Gruppen"
description: "Gruppieren Sie Code-Blöcke in sprachunabhängige, synchronisierte Tabs mit dauerhafter Auswahl in docmd."
---

Der `code-group`-Container verwandelt Standard-Code-Blöcke in synchronisierte Tabs, die über `localStorage` seitenübergreifend erhalten bleiben. Da `code-group` normalisierte Tab-Labels abgleicht, funktioniert es für jede Programmiersprache, jedes CLI-Tool, jeden Paketmanager und jedes Betriebssystem.

## Container-Syntax

````markdown
::: code-group [group:"sync-key"] [no-sync]
```bash [npm]
npm install @docmd/core
```
```bash [pnpm]
pnpm add @docmd/core
```
```python title="Python SDK"
pip install docmd-sdk
```
:::
````

## Optionen & Attribute

| Option / Syntax | Standard | Beschreibung |
| :--- | :--- | :--- |
| ```` ```lang [Label] ```` | Sprachname | Setzt das Tab-Label in eckigen Klammern (vor dem Highlighting entfernt). |
| ```` ```lang title="Label" ```` | Sprachname | Alternative Beschriftung über das `title`-Attribut. |
| ```` ```lang ```` | Automatisch | Wandelt gängige Kürzel automatisch um (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`). |
| `group:"key"` | `"default"` | Benannter Sync-Kanal. Blöcke mit identischem Schlüssel wechseln gemeinsam. |
| `no-sync` / `sync:false` | Synchron | Hält diesen Block unabhängig von anderen Tab-Gruppen. |

## Live-Beispiele

### Synchronisierte Paketmanager-Tabs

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

### Mehrsprachige SDK-Tabs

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

### Unabhängiger Block (`no-sync`)

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::
