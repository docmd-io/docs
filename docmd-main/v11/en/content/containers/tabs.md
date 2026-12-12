---
title: "Tabs"
description: "Organise alternative code snippets, platform instructions, and multi-language content into switchable tabs in docmd."
---

Tabs present mutually exclusive or alternative data sets (such as package manager choices or operating system commands). They condense technical instructions into clean, interactive tabbed containers.

## Container Syntax

```markdown
::: tabs # Outer tab group container opener
::: tab [title:"Tab Label"] [icon:icon_name] # Individual tab item opener
Tab 1 content (code blocks, text, lists)...
::: /tab # Explicit tab item closer

::: tab [title:"Tab Label 2"] [icon:icon_name] # Second tab opener
Tab 2 content...
::: /tab
::: /tabs # Explicit tab group closer
```

## Features & Supported Attributes

| Parameter / Property | Type | Description |
| :--- | :--- | :--- |
| **Tab Label** | `"String"` \| `title:"..."` | Text displayed on the tab selector button (1st positional arg or `title:"..."`). |
| **Iconography** | `icon:NAME` | Optional. Adds a [Lucide](external:https://lucide.dev/icons) icon before the tab label. |
| **Sub-Containers** | `::: tab` ... `::: /tab` | Explicit tab item wrappers. Legacy `== tab` syntax is also fully supported. |
| **Synchronization** | `sync` \| `group:"key"` | Optional. Syncs active tab selection across matching tab groups on the page and across pages via `localStorage`. |
| **Closing Tags** | `::: /tabs`, `::: /tab`, `:::` | Supports explicit named closing tags or generic `:::` closers. |


## Usage Examples

### Package Manager Switcher

Display installation commands across multiple package managers using explicit sub-containers and inline comments:

````markdown
::: tabs # Package manager options
::: tab "pnpm" icon:box # Recommended package manager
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

::: tabs # Package manager options
::: tab "pnpm" icon:box # Recommended package manager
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

### Multi-Language Code Snippets

Group language-specific implementations using tab icons and named closing tags:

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

## Synced Tabs Across Pages

Add `sync` or `group:"<name>"` to keep tab selections synchronized across every matching tab block on the page and persisted in `localStorage` across SPA navigations without viewport scroll jumps:

````markdown
::: tabs group:"os"
::: tab "macOS"
Run `brew install node`
::: /tab
::: tab "Linux"
Run `sudo apt install nodejs`
::: /tab
::: /tabs
````

::: callout tip "Pure Code Tabs? Try ::: code-group" icon:code-2
When your tabs only contain fenced code blocks, [`::: code-group`](./code-group.md) removes the need to wrap each fence in `::: tab` blocks and enables language-agnostic tab syncing by default.
:::

::: callout tip "Legacy == tab Syntax" icon:archive
Existing documentation utilising `== tab` syntax continues to parse smoothly:

```markdown
::: tabs
== tab "JavaScript"
console.log("Legacy syntax");
::: /tabs
```
:::