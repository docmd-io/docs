---
title: "Utilidades de Node y runtime"
description: "Referencia de utilidades del lado del servidor en @docmd/runtime y @docmd/api: normalización de URL, carga de plugins, despachadores de acciones, herramientas fuente y registro de motores."
type: reference
---

`docmd` divide su superficie pública de TypeScript de forma clara entre **`@docmd/api`** (tipos sin dependencias, `defineConfig`, `definePlugin`, `defineTemplate`) y **`@docmd/runtime`** (normalización de URL, cargador de plugins, despachador de acciones, herramientas fuente y registro de motores de ejecución).

## Utilidades de normalización de URL

Importa helpers canónicos de rutas y URL desde `@docmd/runtime` (también reexportados donde los plugins los necesiten):

- **`outputPathToSlug(outputPath)`**: convierte una ruta de salida de compilación (`getting-started/index.html`) en un slug canónico (`getting-started`).
- **`outputPathToPathname(outputPath)`**: convierte una ruta de salida en una ruta relativa a la raíz (`/getting-started/`).
- **`outputPathToCanonical(outputPath, siteUrl)`**: construye una URL canónica absoluta para SEO y sitemaps.
- **`sanitizeUrl(url)`**: elimina esquemas inseguros (`javascript:`, `vbscript:`, `data:` inseguro).
- **`buildAbsoluteUrl(base, localePrefix, versionPrefix, pagePath)`**: compone rutas absolutas respetando idioma y versión de forma limpia.
- **`resolveHref(href)`**: resuelve referencias relativas de Markdown a rutas de directorio.

```typescript
import { buildAbsoluteUrl, sanitizeUrl } from '@docmd/runtime';

const url = buildAbsoluteUrl('/', 'de/', '11/', 'getting-started');
const safe = sanitizeUrl(userProvidedLink);
```

## Cargador de plugins y despacho de acciones

Usa estas primitivas cuando integres el ciclo de vida de plugins de `docmd` dentro de servidores o herramientas de compilación personalizadas:

- **`loadPlugins(config, options)`**: valida descriptores, resuelve plugins núcleo, opcionales y locales, y devuelve registros de hooks ordenados.
- **`createActionDispatcher(hooks, options)`**: conecta acciones RPC de plugins autenticadas por WebSocket o HTTP (`dev` y `serve`).
- **`createSourceTools({ projectRoot })`**: crea helpers de lectura y búsqueda confinados al proyecto que usan los plugins de MCP e IA.

## Cargador de motores y motores personalizados

Inspecciona los motores de ejecución activos o registra una implementación de motor personalizada que cumpla el contrato de sandbox de 12 tareas:

- **`loadEngine(engineName)`**: carga `'js'`, `'rust'` o `'python'` con respaldo automático a `'js'`.
- **`registerEngine(engineName, engineInstance)`**: registra un motor de ejecución personalizado antes de invocar `buildSite()`.

```typescript
import { loadEngine, registerEngine } from '@docmd/runtime';

const engine = await loadEngine('rust');
const files = await engine.run('file:discover', { dir: './docs' });
```

## Exportación de tipos

Importa interfaces compartidas directamente desde `@docmd/api`:
`DocmdConfig`, `UserConfig`, `BlogConfig`, `PluginDescriptor`, `PluginModule`, `TemplateHook`, `TemplateAssetHook`, `PageContext`, `ActionContext` y `WorkerTaskType`.

## Relacionado

::: grids
    ::: grid
        ::: tile "API de compilación y espacios de trabajo" url:"./build.md" icon:"hammer" description:"Invoca buildSite() y buildWorkspace() desde Node.js." /:::
    :::
    ::: grid
        ::: tile "Resumen de motores" url:"../engines/index.md" icon:"cpu" description:"Comprende el contrato de sandbox de 12 tareas compartido por los motores JS, Rust y Python." /:::
    :::
:::
