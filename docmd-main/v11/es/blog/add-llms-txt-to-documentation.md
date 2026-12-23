---
title: "Cómo añadir llms.txt, paquetes OKF y un servidor MCP a tu documentación"
description: "Por qué la documentación HTML tradicional falla con los asistentes de IA y cómo docmd genera automáticamente llms.txt, llms-full.txt, grafos de Open Knowledge Format y un servidor MCP local."
layout: article
date: "2026-12-23"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["IA", "llms.txt", "MCP", "OKF"]
cover: "/assets/images/blog/add-llms-txt-to-documentation.webp"
backLabel: "Volver al blog"
---

Cada vez más desarrolladores descubren y aprenden a usar herramientas a través de Cursor, Claude Code, ChatGPT y Perplexity antes siquiera de hacer clic en un enlace de la barra lateral. Cuando un rastreador de IA o un agente de código descarga un sitio de documentación SPA estándar, a menudo se encuentra con carcasas de JavaScript, código repetitivo de navegación y HTML fragmentado en lugar de documentación técnica limpia.

Tres formatos abiertos resuelven este problema con elegancia en distintas capas: **`llms.txt`** para el descubrimiento web, **Open Knowledge Format (OKF)** para grafos estructurados de conceptos y **MCP (Model Context Protocol)** para consultas en vivo desde el IDE. `docmd` incluye los tres de serie, sin plugins adicionales.

## 1. `llms.txt`, `llms-full.txt` y `llms.json` automáticos

Cada ejecución de `docmd build` activa `@docmd/plugin-llms` de forma automática y genera tres archivos legibles por máquina en la raíz del sitio:

- `/llms.txt`: índice Markdown conciso con el título, la descripción y la URL canónica de cada página.
- `/llms-full.txt`: corpus completo en Markdown en un solo archivo, listo para pegar o enviar a modelos LLM de contexto amplio.
- `/llms.json`: manifiesto JSON tipado para pipelines automatizados de ingesta.

Añade tu `url` canónica en `docmd.config.json` para que los enlaces generados sean absolutos:

```json "docmd.config.json"
{
  "title": "My Library Docs",
  "url": "https://docs.example.com"
}
```

`docmd` también inyecta automáticamente etiquetas de descubrimiento `<link rel="alternate">` en el `<head>` de cada página.

## 2. Paquetes Open Knowledge Format (`okf/`)

`llms-full.txt` funciona muy bien para sitios pequeños, pero los repositorios de documentación con múltiples versiones o 500 páginas superan los límites prácticos de un prompt. `@docmd/plugin-okf` (también habilitado por defecto) compila tu documentación en un paquete de conocimiento estructurado `site/okf/` con metadatos `okf.yaml`, archivos de conceptos tipados y relaciones explícitas entre páginas, para que los pipelines RAG recuperen únicamente los conceptos exactos que necesitan.

## 3. Consultas locales en vivo desde el IDE con `docmd mcp`

Cuando los colaboradores o usuarios trabajan en Cursor, Claude Desktop o Claude Code, pueden consultar tu documentación local directamente por `stdio` mediante JSON-RPC 2.0 sin copiar archivos:

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "my-docs": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs"
    }
  }
}
```

El servidor MCP integrado expone seis herramientas aisladas (`search_docs`, `list_docs`, `read_doc`, `get_config`, `validate_docs` y `get_llms_context`) y suprime los banners de terminal en `stdout` para que los flujos JSON-RPC se analicen sin errores.

## 4. Cómo escribir documentación que los agentes de IA recuperen con precisión

Generar los archivos es solo la mitad del trabajo; la estructura del texto determina si los agentes citan la respuesta correcta:

- **Empieza con la respuesta directa:** coloca la definición concreta, el requisito y el comando principal en las dos primeras frases debajo de cada título de página o `H2`.
- **Usa encabezados claros y descriptivos:** evita bloques de código o jerga críptica en los encabezados (`H2` y `H3` sirven tanto para el índice humano como para etiquetar fragmentos en RAG).
- **Indica valores por defecto y restricciones de forma explícita:** especifica valores concretos (`Node.js 20+`, `false` por defecto, `licencia MIT`) en lugar de descripciones ambiguas.
- **Combínalo con Agent Skills:** ejecuta `npx @docmd/core skills install` para copiar instrucciones `SKILL.md` acordes a tu versión directamente en la carpeta de tu IDE.

## Referencias relacionadas

- [Plugin de contexto LLM (`llms.txt`)](../plugins/llms.md)
- [Plugin de paquetes OKF](../plugins/okf.md)
- [Referencia del servidor MCP](../reference/mcp-server.md)
- [Agent Skills](../reference/skills.md)
