---
title: "Pestañas"
description: "Organiza fragmentos de código alternativos, instrucciones por plataforma y contenido multilenguaje en pestañas intercambiables en docmd."
---

Las pestañas permiten presentar conjuntos de instrucciones alternativos o mutuamente excluyentes (como gestores de paquetes o comandos por sistema operativo). Condensan las instrucciones técnicas en contenedores limpios e interactivos.

## Sintaxis del contenedor

```markdown
::: tabs # Apertura del contenedor de grupo de pestañas
::: tab [title:"Etiqueta de pestaña"] [icon:icon_name] # Apertura de pestaña individual
Contenido de la pestaña 1 (bloques de código, texto, listas)...
::: /tab # Cierre explícito de la pestaña

::: tab [title:"Etiqueta de pestaña 2"] [icon:icon_name] # Apertura de segunda pestaña
Contenido de la pestaña 2...
::: /tab
::: /tabs # Cierre explícito del grupo de pestañas
```

## Funciones y atributos compatibles

| Parámetro / Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| **Etiqueta de pestaña** | `"String"` \| `title:"..."` | Texto mostrado en el botón selector de la pestaña (primer argumento posicional o `title:"..."`). |
| **Iconografía** | `icon:NAME` | Opcional. Añade un icono de [Lucide](external:https://lucide.dev/icons) antes de la etiqueta de la pestaña. |
| **Subcontenedores** | `::: tab` ... `::: /tab` | Envoltorios explícitos por pestaña. También se admite por completo la sintaxis clásica `== tab`. |
| **Sincronización** | `sync` \| `group:"key"` | Opcional. Sincroniza la pestaña activa entre grupos equivalentes de la página y entre páginas mediante `localStorage`. |
| **Etiquetas de cierre** | `::: /tabs`, `::: /tab`, `:::` | Admite etiquetas de cierre explícitas con nombre o cierres genéricos `:::`. |


## Ejemplos de uso

### Selector de gestor de paquetes

Muestra comandos de instalación para distintos gestores de paquetes usando subcontenedores explícitos y comentarios en línea:

````markdown
::: tabs # Opciones de gestor de paquetes
::: tab "pnpm" icon:box # Gestor de paquetes recomendado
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

::: tabs # Opciones de gestor de paquetes
::: tab "pnpm" icon:box # Gestor de paquetes recomendado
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

### Fragmentos de código en varios lenguajes

Agrupa implementaciones por lenguaje usando iconos en las pestañas y etiquetas de cierre con nombre:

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

## Pestañas sincronizadas entre páginas

Añade `sync` o `group:"<nombre>"` para mantener sincronizada la selección de pestañas en todos los bloques coincidentes de la página y guardarla en `localStorage` durante las navegaciones SPA sin saltos de desplazamiento:

````markdown
::: tabs group:"os"
::: tab "macOS"
Ejecuta `brew install node`
::: /tab
::: tab "Linux"
Ejecuta `sudo apt install nodejs`
::: /tab
::: /tabs
````

::: callout tip "¿Pestañas solo con código? Prueba ::: code-group" icon:code-2
Cuando tus pestañas solo contienen bloques de código, [`::: code-group`](./code-group.md) elimina la necesidad de envolver cada bloque en `::: tab` y activa por defecto la sincronización independiente del lenguaje.
:::

## Sintaxis clásica de pestañas

La documentación existente que usa delimitadores `== tab` dentro de `::: tabs` sigue analizándose sin cambios:

```markdown
::: tabs
== tab "JavaScript"
console.log("Sintaxis clásica");
::: /tabs
```
