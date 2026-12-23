---
title: "Servidor MCP"
description: "Expone tu documentación Markdown a Cursor, Claude Desktop, Claude Code, Windsurf y Copilot a través del Model Context Protocol con npx @docmd/core mcp."
---

Ejecuta `npx @docmd/core mcp` dentro de cualquier proyecto de `docmd` para exponer tu documentación Markdown directamente a Cursor, Claude Desktop, Claude Code, Windsurf y otros agentes de programación compatibles con MCP a través de `stdio` JSON-RPC 2.0. Los agentes pueden buscar en la documentación, listar archivos, leer Markdown sin procesar, validar enlaces rotos y obtener el contexto unificado de `llms-full.txt` en local sin configurar servidores adicionales. Los sitios desplegados también pueden exponer las mismas herramientas por HTTP mediante [`docmd serve`](../deployment/docmd-serve#mcp-over-http).

## Inicio y configuración

```bash
docmd mcp
```

### Integración con Claude Desktop

Añade esto a tu archivo `claude_desktop_config.json`:

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs/project"
    }
  }
}
```

### Configuración en Cursor y otros IDEs

Configúralo en los ajustes MCP de tu editor:

```json "mcp_settings.json"
{
  "command": "npx @docmd/core mcp",
  "transport": "stdio"
}
```

## Herramientas disponibles

El servidor MCP expone las siguientes herramientas principales:

| Herramienta | Propósito técnico |
| :--- | :--- |
| **`search_docs`** | Ejecuta búsquedas de texto completo sobre los archivos fuente Markdown. Devuelve rutas de archivos y números de línea coincidentes. Respeta `config.exclude`: los archivos excluidos nunca aparecen en los resultados. |
| **`list_docs`** | Lista rutas relativas de archivos Markdown dentro del espacio de trabajo (opcionalmente filtradas por subdirectorios). Respeta `config.exclude`. |
| **`read_doc`** | Lee el contenido Markdown sin procesar de las rutas indicadas. El acceso está estrictamente confinado a la raíz del proyecto. |
| **`get_config`** | Inspecciona los parámetros de configuración resueltos (`docmd.config.json`). Las claves confidenciales (tokens de API, identificadores secretos) se censuran automáticamente. |
| **`validate_docs`** | Ejecuta comprobaciones de validación de enlaces sobre los archivos Markdown fuente. Devuelve informes de enlaces rotos con las ubicaciones destino. Respeta `config.exclude`. |
| **`get_llms_context`** | Obtiene cargas de contexto unificado `llms-full.txt` optimizadas para la ingestión en prompts de LLM. |

## MCP sobre HTTP

[`docmd serve`](../deployment/docmd-serve#mcp-over-http) puede exponer estas herramientas en `POST /mcp` en el servidor de producción. Está desactivado por defecto:

```json "docmd.config.json"
{
  "serve": {
    "mcp": { "enabled": true, "origins": [] }
  }
}
```

Por HTTP, las herramientas son de solo lectura: `get_llms_context` devuelve el archivo `llms-full.txt` del sitio servido en lugar de recompilarlo. Toda petición con cabecera `Origin` debe coincidir con `serve.mcp.origins`; las peticiones sin ella (clientes MCP fuera del navegador) se aceptan. El endpoint no mantiene estado: una respuesta JSON por petición, sin sesiones.

```bash
claude mcp add --transport http docmd https://docs.example.com/mcp
```

## Detalles de conformidad con el protocolo

`docmd` es compatible con la especificación estándar de MCP:

* **Mecanismo de transporte**: `stdio` (mensajes JSON-RPC 2.0 sobre entrada/salida estándar); HTTP sin estado bajo `docmd serve`.
* **Registro de eventos**: diagnósticos fuera de banda emitidos por `stderr`.
* **Flujo del ciclo de vida**: `initialize` : `notifications/initialized` : invocaciones de herramientas.
* **Capacidades**: expone `tools`, `resources` y `prompts`.

## Controles de seguridad

* **Aislamiento de proceso local**: `docmd mcp` opera estrictamente como un proceso hijo sin abrir puertos de red externos. Sobre HTTP, el endpoint es opcional, de solo lectura y no incluye autenticación propia: protégelo con tu proxy inverso si tu documentación es privada.
* **Verificación de límites de ruta**: las operaciones de lectura y escritura de archivos están restringidas al directorio raíz del proyecto, y `read_doc` únicamente devuelve archivos Markdown dentro del directorio fuente.
* **Cumplimiento de `config.exclude`**: `search_docs`, `list_docs` y `validate_docs` respetan los patrones glob de `config.exclude` definidos en tu configuración; los archivos y directorios excluidos de la compilación del sitio quedan igualmente excluidos de los resultados de las herramientas MCP. Esto asegura que los agentes de IA solo vean la documentación publicada intencionadamente.

::: callout tip "Cuándo usar MCP o llms.txt" icon:zap
Usa **MCP** cuando los agentes de IA necesiten acceso interactivo mediante herramientas para buscar archivos o validar enlaces mientras editan código. Usa **`llms-full.txt`** cuando entregues el contexto completo del sitio en una sola operación de prompt.
:::
