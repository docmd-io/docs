---
title: "Code-Gruppen"
description: "Gruppieren Sie Codeblöcke in sprachunabhängige, synchronisierte Tabs, die Lesereinstellungen seitenübergreifend merken."
---

Der `code-group`-Container verwandelt normale Codeblöcke in synchronisierte Tab-Ansichten, deren Auswahl per `localStorage` auf der aktuellen Seite und seitenübergreifend erhalten bleibt. Da normalisierte Tab-Namen abgeglichen werden, funktioniert dies für jede Sprache, jeden Paketmanager und jedes Betriebssystem.

## Container-Syntax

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

## Funktionen & Attribute

| Attribut / Syntax | Beschreibung |
| :--- | :--- |
| ```` ```lang [Label] ```` | Setzt die Tab-Beschriftung in eckigen Klammern (wird vor dem Highlighting entfernt). |
| ```` ```lang title="Label" ```` | Alternative Beschriftung über das `title`-Attribut. |
| ```` ```lang ```` | Erkennt gängige Sprachen automatisch (`ts` -> `TypeScript`, `py` -> `Python`, `rs` -> `Rust`, `go` -> `Go`). |
| `group:"key"` | Optionaler benannter Synchronisationsschlüssel. Ohne Angabe wird automatisch nach Tab-Label synchronisiert. |
| `no-sync` oder `sync:false` | Deaktiviert die Synchronisation für eine einzelne Code-Gruppe. |

## Live-Beispiel

Ein Wechsel im ersten Block synchronisiert den zweiten Block sofort ohne Sprung der Scrollposition:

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

::: callout tip "Rich Markdown in Tabs?" icon:layers
Nutzen Sie [`::: tabs`](./tabs.md) mit `::: tabs sync` oder `::: tabs group:"name"`, wenn Tab-Inhalte Texte, Bilder, Tabellen oder verschachtelte Container enthalten.
:::
