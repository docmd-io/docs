---
title: "Build- & Workspace-API"
description: "Programmatische Node.js-API für typisierte Konfiguration, statische Site-Builds, Live-Editor-Exporte und Multi-Projekt-Workspaces."
type: reference
---

Importiere `@docmd/core` in Node.js-Skripten oder eigenen CI-Tools, um Konfigurationen zu validieren, einzelne Dokumentationsseiten zu kompilieren, Live-Editor-Bundles zu exportieren oder Multi-Projekt-Workspaces programmatisch zu steuern.

## Installation

```bash
npm install -D @docmd/core
```

## Typisierter Konfigurations-Helfer

`defineConfig()` wird sowohl aus `@docmd/core` als auch aus `@docmd/api` exportiert, bietet strikte TypeScript-Autovervollständigung und erkennt Tippfehler bei Root-Schlüsseln sofort:

```typescript "docmd.config.ts"
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: 'Acme Docs',
  template: 'default',
  theme: { palette: 'indigo', appearance: 'system' },
  cloud: { projectId: 'docmd_your_project_id', assistant: true }
});
```

## Statischer Site-Build

Verwende `buildSite(configPath, options)`, um eine Dokumentationsseite programmatisch zu erstellen:

```typescript
import { buildSite } from '@docmd/core';

await buildSite('./docmd.config.json', {
  isDev: false,
  offline: false,
  zeroConfig: false
});
```

## Live-Editor-Build

Verwende `buildLive(options)`, um ein eigenständiges `@docmd/live`-Studio-Bundle zu kompilieren:

```typescript
import { buildLive } from '@docmd/core';

await buildLive({
  serve: false,
  port: 3000
});
```

## Funktionen für Multi-Projekt-Workspaces

`@docmd/core` exportiert vier Hilfsfunktionen für die Workspace-Orchestrierung:

- **`isWorkspace(config)`**: Gibt `true` zurück, wenn ein Konfigurationsobjekt `workspace.projects` deklariert.
- **`detectWorkspace(configPath)`**: Löst eine Workspace-Root-Konfiguration auf und normalisiert sie (`WorkspaceRootConfig | null`).
- **`buildWorkspace(config, options)`**: Kompiliert alle Workspace-Projekte in das gemeinsame Ausgabeverzeichnis.
- **`devWorkspace(config, options)`**: Startet den Workspace-Dev-Server mit gezielten Hot-Rebuilds pro Projekt.

```typescript
import { detectWorkspace, buildWorkspace } from '@docmd/core';

const workspace = await detectWorkspace('./docmd.config.json');
if (workspace) {
  await buildWorkspace(workspace, { quiet: false });
}
```

## Beispiel für eine eigene CI-Pipeline

Generiere Markdown aus externen Schemas, bevor du deine statische Seite kompilierst:

```typescript
import { buildSite } from '@docmd/core';
import { writeFile } from 'node:fs/promises';

await writeFile('./docs/generated-status.md', '---\ntitle: Status\n---\n\nAll systems operational.');
await buildSite('./docmd.config.json');
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Plugin-SDK" url:"./plugins.md" icon:"puzzle" description:"Hänge dich mit definePlugin() direkt in den Build-Lebenszyklus ein." /:::
    :::
    ::: grid
        ::: tile "Node- & Runtime-Utilities" url:"./node.md" icon:"server" description:"Entdecke URL-Helfer, Plugin-Loader und Engine-Registrierung." /:::
    :::
:::
