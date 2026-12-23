---
title: "Node- & Runtime-Utilities"
description: "Referenz für serverseitige Utilities in @docmd/runtime und @docmd/api: URL-Normalisierung, Plugin-Laden, Action-Dispatcher, Source-Tools und Engine-Registrierung."
type: reference
---

`docmd` trennt seine öffentliche TypeScript-Oberfläche sauber zwischen **`@docmd/api`** (Typen ohne Abhängigkeiten, `defineConfig`, `definePlugin`, `defineTemplate`) und **`@docmd/runtime`** (URL-Normalisierung, Plugin-Loader, Action-Dispatcher, Source-Tools und Registry für Ausführungs-Engines).

## Utilities zur URL-Normalisierung

Importiere kanonische Pfad- und URL-Helfer aus `@docmd/runtime` (bei Bedarf für Plugins auch re-exportiert):

- **`outputPathToSlug(outputPath)`**: Wandelt einen Build-Ausgabepfad (`getting-started/index.html`) in einen kanonischen Slug (`getting-started`) um.
- **`outputPathToPathname(outputPath)`**: Wandelt einen Ausgabepfad in einen root-relativen Pfadnamen (`/getting-started/`) um.
- **`outputPathToCanonical(outputPath, siteUrl)`**: Erstellt eine absolute kanonische URL für SEO und Sitemaps.
- **`sanitizeUrl(url)`**: Entfernt unsichere Schemata (`javascript:`, `vbscript:`, unsicheres `data:`).
- **`buildAbsoluteUrl(base, localePrefix, versionPrefix, pagePath)`**: Setzt sprach- und versionsbewusste absolute Pfade sauber zusammen.
- **`resolveHref(href)`**: Löst relative Markdown-Verweise in Verzeichnisrouten auf.

```typescript
import { buildAbsoluteUrl, sanitizeUrl } from '@docmd/runtime';

const url = buildAbsoluteUrl('/', 'de/', '11/', 'getting-started');
const safe = sanitizeUrl(userProvidedLink);
```

## Plugin-Loader und Action-Dispatch

Verwende diese Bausteine, wenn du den Plugin-Lebenszyklus von `docmd` in eigene Build-Tools oder Server einbettest:

- **`loadPlugins(config, options)`**: Validiert Deskriptoren, löst Core-, optionale und lokale Plugins auf und gibt geordnete Hook-Registries zurück.
- **`createActionDispatcher(hooks, options)`**: Verdrahtet authentifizierte WebSocket-/HTTP-RPC-Plugin-Actions (`dev` und `serve`).
- **`createSourceTools({ projectRoot })`**: Erstellt auf das Projekt begrenzte Lese- und Suchhelfer, die von MCP- und KI-Plugins genutzt werden.

## Engine-Loader und eigene Engines

Prüfe aktive Ausführungs-Engines oder registriere eine eigene Engine-Implementierung gemäß dem 12-Task-Sandbox-Vertrag:

- **`loadEngine(engineName)`**: Lädt `'js'`, `'rust'` oder `'python'` mit automatischem Fallback auf `'js'`.
- **`registerEngine(engineName, engineInstance)`**: Registriert eine eigene Ausführungs-Engine vor dem Aufruf von `buildSite()`.

```typescript
import { loadEngine, registerEngine } from '@docmd/runtime';

const engine = await loadEngine('rust');
const files = await engine.run('file:discover', { dir: './docs' });
```

## Typ-Exporte

Importiere gemeinsame Interfaces direkt aus `@docmd/api`:
`DocmdConfig`, `UserConfig`, `BlogConfig`, `PluginDescriptor`, `PluginModule`, `TemplateHook`, `TemplateAssetHook`, `PageContext`, `ActionContext` und `WorkerTaskType`.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Build- & Workspace-API" url:"./build.md" icon:"hammer" description:"Rufe buildSite() und buildWorkspace() aus Node.js heraus auf." /:::
    :::
    ::: grid
        ::: tile "Engines-Übersicht" url:"../engines/index.md" icon:"cpu" description:"Verstehe den 12-Task-Sandbox-Vertrag für JS-, Rust- und Python-Engines." /:::
    :::
:::
