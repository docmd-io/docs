---
title: "Tabs"
description: "Ordne alternative Code-Snippets, plattformspezifische Anleitungen und mehrsprachige Inhalte in umschaltbaren Tabs in docmd an."
---

Tabs stellen sich gegenseitig ausschließende oder alternative Varianten dar (zum Beispiel verschiedene Paketmanager oder Betriebssystembefehle). So bündelst du technische Anleitungen kompakt in aufgeräumten, interaktiven Tab-Containern.

## Container-Syntax

```markdown
::: tabs # Äußerer Container für die Tab-Gruppe
::: tab [title:"Tab-Beschriftung"] [icon:icon_name] # Öffnet einen einzelnen Tab
Inhalt von Tab 1 (Codeblöcke, Text, Listen)...
::: /tab # Expliziter Abschluss des Tabs

::: tab [title:"Tab-Beschriftung 2"] [icon:icon_name] # Öffnet den zweiten Tab
Inhalt von Tab 2...
::: /tab
::: /tabs # Expliziter Abschluss der Tab-Gruppe
```

## Funktionen & unterstützte Attribute

| Parameter / Eigenschaft | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Tab-Beschriftung** | `"String"` \| `title:"..."` | Text auf der Tab-Schaltfläche (1. Positionsargument oder `title:"..."`). |
| **Icons** | `icon:NAME` | Optional. Fügt ein [Lucide](external:https://lucide.dev/icons)-Icon vor der Tab-Beschriftung ein. |
| **Untercontainer** | `::: tab` ... `::: /tab` | Explizite Tab-Wrapper. Die ältere `== tab`-Syntax wird ebenfalls vollständig unterstützt. |
| **Synchronisation** | `sync` \| `group:"key"` | Optional. Synchronisiert den aktiven Tab über passende Tab-Gruppen hinweg auf der Seite und seitenübergreifend per `localStorage`. |
| **Schließende Tags** | `::: /tabs`, `::: /tab`, `:::` | Unterstützt explizit benannte schließende Tags oder generische `:::`-Abschlüsse. |


## Anwendungsbeispiele

### Paketmanager-Auswahl

Zeige Installationsbefehle für verschiedene Paketmanager mit expliziten Untercontainern und Inline-Kommentaren:

````markdown
::: tabs # Paketmanager-Optionen
::: tab "pnpm" icon:box # Empfohlener Paketmanager
```bash
pnpm add @docmd/core
```
::: /tab

::: tab "npm" icon:terminal
```bash
npm install @docmd/core
```
::: /tab

::: tab "yarn" icon:package
```bash
yarn add @docmd/core
```
::: /tab
::: /tabs
````

::: tabs # Paketmanager-Optionen
::: tab "pnpm" icon:box # Empfohlener Paketmanager
```bash
pnpm add @docmd/core
```
::: /tab

::: tab "npm" icon:terminal
```bash
npm install @docmd/core
```
::: /tab

::: tab "yarn" icon:package
```bash
yarn add @docmd/core
```
::: /tab
::: /tabs

### Mehrsprachige Code-Snippets

Gruppiere sprachspezifische Beispiele mit Tab-Icons und benannten schließenden Tags:

````markdown
::: tabs
::: tab title:"TypeScript" icon:hexagon
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
::: /tab

::: tab title:"JavaScript" icon:braces
```javascript
const { build } = require('@docmd/core');
build('./docmd.config.json');
```
::: /tab
::: /tabs
````

::: tabs
::: tab title:"TypeScript" icon:hexagon
```typescript
import { build } from '@docmd/core';
await build('./docmd.config.json');
```
::: /tab

::: tab title:"JavaScript" icon:braces
```javascript
const { build } = require('@docmd/core');
build('./docmd.config.json');
```
::: /tab
::: /tabs

## Synchronisierte Tabs über Seiten hinweg

Füge `sync` oder `group:"<name>"` hinzu, damit Tab-Auswahlen über alle passenden Tab-Blöcke auf der Seite synchron bleiben und per `localStorage` auch nach SPA-Seitenwechseln ohne unerwünschte Scroll-Sprünge erhalten bleiben:

````markdown
::: tabs group:"os"
::: tab "macOS"
Führe `brew install node` aus
::: /tab
::: tab "Linux"
Führe `sudo apt install nodejs` aus
::: /tab
::: /tabs
````

::: callout tip "Reine Code-Tabs? Probiere ::: code-group" icon:code-2
Wenn deine Tabs ausschließlich Codeblöcke enthalten, erspart dir [`::: code-group`](./code-group.md) das Umschließen mit `::: tab`-Blöcken und aktiviert standardmäßig die sprachunabhängige Tab-Synchronisation.
:::

## Ältere Tab-Syntax

Bestehende Dokumentationen mit `== tab`-Trennern innerhalb von `::: tabs` werden weiterhin unverändert geparst:

```markdown
::: tabs
== tab "JavaScript"
console.log("Legacy syntax");
::: /tabs
```
