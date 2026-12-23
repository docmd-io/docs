---
title: "Uso de plugins"
description: "Instala, configura, desactiva y delimita el alcance de los 12 plugins integrados de docmd, los 4 plugins oficiales opcionales y los paquetes de terceros."
type: concept
---

`docmd` incluye 12 plugins principales dentro de `@docmd/core` y 4 plugins oficiales opcionales que se instalan bajo demanda. También puedes añadir plugins de terceros mediante tu gestor de paquetes o crear los tuyos propios con el [SDK de plugins](../api/plugins.md).

![Ilustración del ecosistema de plugins](/assets/images/docs/plugins-ecosystem.webp){.size-large .align-centre}

## Gestión de plugins con la CLI

```bash
# Instala un plugin oficial y regístralo en docmd.config.json
npx @docmd/core add iconify

# Elimina un plugin y límpialo de docmd.config.json
npx @docmd/core remove iconify
```

Pasa `-V` (`--verbose`) para inspeccionar los registros completos del gestor de paquetes. Si añades la clave de un plugin oficial directamente en `docmd.config.json` antes de instalarlo, `docmd` instala automáticamente la versión correspondiente de `@docmd/plugin-*` en la siguiente compilación.

## Plugins principales incluidos

Estos 12 plugins vienen integrados dentro de `@docmd/core`. Once se ejecutan automáticamente (puedes desactivar cualquiera con `false` o `{ "enabled": false }`); **`ai` es opcional** y no emite ningún recurso al cliente hasta que configures `cloud` en el nivel superior o `plugins.ai`:

| Plugin | Clave | Valor por defecto | Propósito |
| :--- | :--- | :---: | :--- |
| [Búsqueda](./search.md) | `search` | Activado | Búsqueda de texto completo sin conexión con MiniSearch y vectores semánticos Int8 opcionales |
| [SEO](./seo.md) | `seo` | Activado | Etiquetas meta, OpenGraph, tarjetas de Twitter, JSON-LD, `robots.txt` y reglas para bots de IA |
| [Mapa del sitio](./sitemap.md) | `sitemap` | Activado | Genera `sitemap.xml` (requiere `url` en la configuración) |
| [Analítica](./analytics.md) | `analytics` | Activado (inactivo hasta configurarlo) | 9 proveedores de analítica más seguimiento automático unificado de eventos |
| [LLMs](./llms.md) | `llms` | Activado | Genera `llms.txt`, `llms-full.txt` y `llms.json` |
| [Paquete OKF](./okf.md) | `okf` | Activado | Genera manifiestos en formato Open Knowledge Format y grafo de conceptos opcional |
| [Mermaid](./mermaid.md) | `mermaid` | Activado (condicional) | Renderiza diagramas Mermaid con carga condicional de fragmentos ESM |
| [Integración con Git](./git.md) | `git` | Activado (si es repo Git) | Fechas de última actualización, historial de commits y enlaces de edición |
| [OpenAPI](./openapi.md) | `openapi` | Activado (condicional) | Documentación estática OpenAPI 3.x con consola interactiva Mock/Live |
| [Playground](./playground.md) | `playground` | Activado (condicional) | Entorno interactivo de pruebas para JS, HTML y CSS |
| [MDX](../content/mdx.md) | `mdx` | Activado | Componentes JSX en tiempo de compilación y expresiones aisladas mediante `lite-mdx` |
| [Asistente de IA](./ai.md) | `ai` | **Opcional** | Asistente RAG fundamentado mediante [Cloud Relay](../configuration/cloud.md) o BYOK autoalojado |

## Plugins oficiales opcionales

Instala plugins opcionales con `npx @docmd/core add <nombre>` o decláralos bajo `plugins` para su instalación automática:

| Plugin | Comando de instalación | Entorno | Propósito |
| :--- | :--- | :--- | :--- |
| [Iconify](./iconify.md) | `npx @docmd/core add iconify` | Estático | Más de 200 000 iconos vectoriales incrustados al compilar y cacheados en local |
| [Matemáticas (KaTeX)](./math.md) | `npx @docmd/core add math` | Estático | Ecuaciones LaTeX/KaTeX en tiempo de compilación con carga condicional de CSS |
| [Soporte PWA](./pwa.md) | `npx @docmd/core add pwa` | Estático | `manifest.webmanifest` y service worker con caché sin conexión |
| [Hilos (Threads)](./threads.md) | `npx @docmd/core add threads` | Servidor en vivo (`docmd serve`) | Comentarios de revisión nativos en Markdown con sincronización Git |

## Plugins de terceros

Instala plugins de la comunidad o internos con tu gestor de paquetes y regístralos mediante el nombre completo del paquete (o una ruta relativa desde la raíz del proyecto):

```json "docmd.config.json"
{
  "plugins": {
    "my-custom-plugin": {
      "enabled": true
    }
  }
}
```

## Alcance por página y en diseños en blanco

Sobrescribe los plugins globalmente en páginas `layout: blank` o archivo por archivo en el frontmatter YAML:

```yaml
---
title: "Página independiente"
layout: blank
plugins:
  math: true
  threads: false
---
```

## Garantías de aislamiento y seguridad

Cada descriptor de plugin se valida al arrancar, las llamadas a hooks están aisladas frente a fallos para que un plugin no pueda detener la compilación y los plugins solo pueden ejecutar las capacidades declaradas en su descriptor.

## Relacionado

::: grids
    ::: grid
        ::: tile "SDK de plugins" url:"../api/plugins.md" icon:"code-2" description:"Crea plugins tipados con definePlugin(), hooks del ciclo de vida y acciones RPC." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"../configuration/cloud.md" icon:"cloud" description:"Activa el Asistente de IA opcional sin infraestructura de backend." /:::
    :::
:::
