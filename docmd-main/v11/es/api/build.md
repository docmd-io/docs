---
title: "API de compilación y espacios de trabajo"
description: "API programática en Node.js para configuración tipada, compilación de sitios estáticos, exportaciones del Editor en vivo y espacios de trabajo multiproyecto."
type: reference
---

Importa `@docmd/core` en scripts de Node.js o herramientas de CI personalizadas para validar configuraciones, compilar sitios de documentación individuales, exportar paquetes del Editor en vivo u orquestar espacios de trabajo multiproyecto de forma programática.

## Instalación

```bash
npm install -D @docmd/core
```

## Helper de configuración tipada

Exportado tanto desde `@docmd/core` como desde `@docmd/api`, `defineConfig()` ofrece autocompletado estricto en TypeScript y detecta errores tipográficos en las claves de nivel raíz:

```typescript "docmd.config.ts"
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: 'Acme Docs',
  template: 'default',
  theme: { palette: 'indigo', appearance: 'system' },
  cloud: { projectId: 'docmd_your_project_id', assistant: true }
});
```

## Compilación de sitio estático

Usa `buildSite(configPath, options)` para compilar un sitio de documentación desde código:

```typescript
import { buildSite } from '@docmd/core';

await buildSite('./docmd.config.json', {
  isDev: false,
  offline: false,
  zeroConfig: false
});
```

## Compilación del Editor en vivo

Usa `buildLive(options)` para compilar un paquete independiente del estudio `@docmd/live`:

```typescript
import { buildLive } from '@docmd/core';

await buildLive({
  serve: false,
  port: 3000
});
```

## Funciones para espacios de trabajo multiproyecto

`@docmd/core` exporta cuatro helpers para orquestar espacios de trabajo:

- **`isWorkspace(config)`**: devuelve `true` si el objeto de configuración declara `workspace.projects`.
- **`detectWorkspace(configPath)`**: resuelve y normaliza la configuración raíz de un espacio de trabajo (`WorkspaceRootConfig | null`).
- **`buildWorkspace(config, options)`**: compila todos los proyectos del espacio de trabajo en el directorio de salida consolidado.
- **`devWorkspace(config, options)`**: inicia el servidor de desarrollo del espacio de trabajo con recompilaciones en caliente selectivas por proyecto.

```typescript
import { detectWorkspace, buildWorkspace } from '@docmd/core';

const workspace = await detectWorkspace('./docmd.config.json');
if (workspace) {
  await buildWorkspace(workspace, { quiet: false });
}
```

## Ejemplo de pipeline de CI personalizado

Genera archivos Markdown a partir de esquemas externos antes de compilar tu sitio estático:

```typescript
import { buildSite } from '@docmd/core';
import { writeFile } from 'node:fs/promises';

await writeFile('./docs/generated-status.md', '---\ntitle: Status\n---\n\nAll systems operational.');
await buildSite('./docmd.config.json');
```

## Relacionado

::: grids
    ::: grid
        ::: tile "SDK de plugins" url:"./plugins.md" icon:"puzzle" description:"Conéctate directamente al ciclo de vida de compilación con definePlugin()." /:::
    :::
    ::: grid
        ::: tile "Utilidades de Node y runtime" url:"./node.md" icon:"server" description:"Explora helpers de URL, cargadores de plugins y registro de motores." /:::
    :::
:::
