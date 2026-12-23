---
title: "SDK de plugins"
description: "Crea plugins tipados para docmd usando definePlugin() de @docmd/api, hooks del ciclo de vida de compilación, recursos condicionales, tareas en worker y acciones RPC del servidor en vivo."
type: reference
---

Un plugin de `docmd` es un módulo ES que exporta un descriptor y hooks tipados del ciclo de vida mediante `definePlugin()` de `@docmd/api`. Cada invocación de hook valida permisos y aísla fallos para que un plugin de terceros no pueda corromper ni interrumpir la compilación de forma silenciosa.

## Instalación y metadatos del paquete

Instala `@docmd/api` como dependencia de desarrollo (tipos ligeros y helpers sin sobrecarga en tiempo de ejecución):

```bash
npm install -D @docmd/api
```

Declara los metadatos de tu plugin en `package.json` dentro del espacio de nombres `"docmd"`:

```json "package.json"
{
  "name": "docmd-plugin-reading-badge",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "docmd": {
    "key": "reading-badge",
    "kind": "plugin",
    "capabilities": ["markdown", "assets"]
  }
}
```

Define `"requiresLiveServer": true` en el descriptor si tu plugin escribe archivos o gestiona acciones WebSocket/HTTP (se omitirá automáticamente en compilaciones estáticas `docmd build` y se activará en `docmd dev` / `docmd serve`).

## Ejemplo mínimo de plugin tipado

Crea un plugin local o publicado usando `definePlugin()`:

```typescript "plugins/reading-badge.ts"
import { definePlugin } from '@docmd/api';

export default definePlugin({
  plugin: {
    name: 'reading-badge',
    capabilities: ['markdown', 'head']
  },
  phase: 'transform',
  markdownSetup(md, opts) {
    // Registra reglas de markdown-it o transformaciones de contenedores personalizados
  },
  generateMetaTags(config, page) {
    return `<meta name="x-docmd-reading-time" content="${page.readingTime || 1}">`;
  }
});
```

Registra un plugin local en `docmd.config.json` (por seguridad debe permanecer dentro de la raíz del proyecto):

```json "docmd.config.json"
{
  "plugins": {
    "./plugins/reading-badge.js": { "enabled": true }
  }
}
```

## Hooks del ciclo de vida

| Hook | Fase / disparador | Propósito |
| :--- | :--- | :--- |
| `markdownSetup(md, opts)` | Inicio del parser | Registrar reglas de `markdown-it` y contenedores personalizados. |
| `onBeforeBuild(ctx)` | Precompilación | Obtener datos externos o preparar índices antes de compilar las páginas. |
| `onRouteGraph(ctx)` | Descubrimiento de rutas | Inspeccionar o enriquecer el grafo de rutas resuelto de todas las páginas. |
| `onBeforeRender(ctx)` | Por página | Modificar `PageContext`, el frontmatter o el HTML inyectado antes de renderizar la plantilla. |
| `generateMetaTags(config, page, root)` | `<head>` por página | Inyectar elementos `<meta>` y `<link>`. |
| `generateScripts(config, opts)` | Scripts por página | Inyectar scripts en línea o externos en `<head>` o antes de `</body>`. |
| `getAssets(opts)` | Copia de recursos | Registrar archivos CSS/JS con predicados `condition` opcionales para no emitir recursos sin usar. |
| `onPostBuild(ctx)` | Postcompilación | Generar manifiestos (`llms.txt`, `sitemap.xml`, `okf/`, índices de búsqueda). |
| `onWorkspacePostBuild(ctx)` | Postcompilación de espacio de trabajo | Ejecutarse una sola vez cuando todos los proyectos del espacio de trabajo terminen de compilarse. |
| `translations(localeId)` | i18n | Proveer mapas de cadenas localizadas de interfaz para los widgets del plugin. |
| `actions` / `onServerReady` | Servidor en vivo (`dev`/`serve`) | Registrar controladores RPC autenticados por WebSocket/HTTP (`ctx.caller`). |

## Inyección condicional de recursos

Adjunta un callback `condition` a los hooks de recursos para que el CSS y JS del plugin solo se inyecten en las páginas que realmente utilicen tu funcionalidad:

```typescript
templateAssets: [
  {
    type: 'css',
    path: pathOf('../assets/css/widget.css'),
    position: 'head',
    condition: (ctx) => ctx.html.includes('class="my-widget"')
  }
]
```

## Aceleración de motor y tareas en worker

Envía operaciones pesadas de E/S, consultas de Git o cálculo vectorial a través de `ctx.runWorkerTask(taskType, payload)`. Las tareas se enrutan de forma transparente al motor (`js`, `rust` o `python`) que el usuario tenga configurado.

## Alcance de plugins en diseños en blanco

De forma predeterminada, los plugins pueden comprobar `page.frontmatter.layout === 'blank'` (o la opción heredada `noStyle: true`) y respetar las anulaciones por página en `frontmatter.plugins`.

## Relacionado

::: grids
    ::: grid
        ::: tile "SDK de plantillas" url:"./templates.md" icon:"layout-template" description:"Crea plantillas personalizadas usando defineTemplate() y 12 slots de diseño." /:::
    :::
    ::: grid
        ::: tile "Utilidades de Node y runtime" url:"./node.md" icon:"server" description:"Usa normalización de URL, cargadores de plugins y despachadores de acciones." /:::
    :::
    ::: grid
        ::: tile "Uso de plugins" url:"../plugins/index.md" icon:"puzzle" description:"Instala, configura y acota plugins oficiales y de terceros." /:::
    :::
:::
