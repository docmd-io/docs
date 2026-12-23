---
title: "Build & Workspace API"
description: "Programmatic Node.js API for typed configuration, static site builds, Live Editor exports, and multi-project workspaces."
type: reference
---

Import `@docmd/core` in Node.js scripts or custom CI tooling to validate configuration, compile single documentation sites, export Live Editor bundles, or orchestrate multi-project workspaces programmatically.

## Installation

```bash
npm install -D @docmd/core
```

## Typed configuration helper

Exported from both `@docmd/core` and `@docmd/api`, `defineConfig()` provides strict TypeScript autocomplete and catches root-level key typos:

```typescript "docmd.config.ts"
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: 'Acme Docs',
  template: 'default',
  theme: { palette: 'indigo', appearance: 'system' },
  cloud: { projectId: 'docmd_your_project_id', assistant: true }
});
```

## Static site build

Use `buildSite(configPath, options)` to compile a documentation site programmatically:

```typescript
import { buildSite } from '@docmd/core';

await buildSite('./docmd.config.json', {
  isDev: false,
  offline: false,
  zeroConfig: false
});
```

## Live Editor build

Use `buildLive(options)` to compile a standalone `@docmd/live` studio bundle:

```typescript
import { buildLive } from '@docmd/core';

await buildLive({
  serve: false,
  port: 3000
});
```

## Multi-project workspace functions

`@docmd/core` exports four workspace orchestration helpers:

- **`isWorkspace(config)`**: returns `true` if a config object declares `workspace.projects`.
- **`detectWorkspace(configPath)`**: resolves and normalises a workspace root config (`WorkspaceRootConfig | null`).
- **`buildWorkspace(config, options)`**: compiles all workspace projects into the consolidated output directory.
- **`devWorkspace(config, options)`**: starts the workspace dev server with targeted per-project hot rebuilds.

```typescript
import { detectWorkspace, buildWorkspace } from '@docmd/core';

const workspace = await detectWorkspace('./docmd.config.json');
if (workspace) {
  await buildWorkspace(workspace, { quiet: false });
}
```

## Custom CI pipeline example

Generate Markdown from external schemas before compiling your static site:

```typescript
import { buildSite } from '@docmd/core';
import { writeFile } from 'node:fs/promises';

await writeFile('./docs/generated-status.md', '---\ntitle: Status\n---\n\nAll systems operational.');
await buildSite('./docmd.config.json');
```

## Related

::: grids
    ::: grid
        ::: tile "Plugin SDK" url:"./plugins.md" icon:"puzzle" description:"Hook directly into the build lifecycle with definePlugin()." /:::
    :::
    ::: grid
        ::: tile "Node & Runtime Utilities" url:"./node.md" icon:"server" description:"Explore URL helpers, plugin loaders, and engine registration." /:::
    :::
:::
