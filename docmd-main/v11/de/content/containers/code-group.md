---
title: "Code-Gruppen"
description: "Gruppiere Codeblöcke in sprachunabhängigen, synchronisierten Tabs, die sich die Auswahl der Lesenden seitenübergreifend in docmd merken."
---

Der Container `code-group` verwandelt gewöhnliche Codeblöcke in umschaltbare Tabs, die sowohl auf der aktuellen Seite als auch über Seitenwechsel hinweg per `localStorage` synchron bleiben. Anders als Widgets, die nur für Paketmanager gedacht sind, gleicht `code-group` normalisierte Tab-Beschriftungen ab und funktioniert daher mit jeder Programmiersprache, Runtime, CLI oder jedem Betriebssystem.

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
| ```` ```lang [Label] ```` | Sprachname | Legt die Tab-Beschriftung per Klammernotation fest (wird vor dem Syntax-Highlighting entfernt). |
| ```` ```lang title="Label" ```` | Sprachname | Legt die Tab-Beschriftung über das Standard-Attribut `title` von Codeblöcken fest. |
| ```` ```lang ```` | Automatisch zugeordnet | Ordnet gängige Kurzformen automatisch zu (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`, `sh` -> `Shell`). |
| `group:"key"` | `"default"` | Benannter Synchronisationskanal. Gruppen mit demselben Schlüssel schalten gemeinsam um und speichern die Wahl in `localStorage`. |
| `no-sync` / `sync:false` | Synchronisiert | Hält eine einzelne Code-Gruppe unabhängig, sodass Klicks auf ihre Tabs keine anderen Blöcke beeinflussen. |

## Live-Beispiele

### Synchronisierte Paketmanager-Tabs

Wechsle den Tab im ersten Block und beobachte, wie sich der zweite Block sofort aktualisiert, ohne zu scrollen:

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

### Unabhängiger Block ohne Synchronisation

Dieser Block verwendet `no-sync`, sodass das Umschalten zwischen `Linux` und `macOS` keine andere Tab-Gruppe auf der Seite verändert:

::: code-group no-sync
```bash [macOS]
brew install docmd
```
```bash [Linux]
curl -fsSL https://docmd.io/install.sh | sh
```
:::

::: callout tip "Umfangreiches Markdown innerhalb von Tabs nötig?" icon:layers
Nutze [`::: tabs`](./tabs.md) mit `::: tabs sync` oder `::: tabs group:"name"`, wenn Tab-Bereiche neben reinen Codeblöcken auch Fließtext, Bilder, Tabellen oder verschachtelte Container enthalten sollen.
:::
