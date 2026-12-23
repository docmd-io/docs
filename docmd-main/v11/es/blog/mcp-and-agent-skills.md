---
title: "Cómo conectar tu documentación a Cursor y Claude con MCP y Agent Skills"
description: "Combina docmd mcp y docmd skills para que los agentes de código busquen en la documentación en vivo, validen enlaces y escriban Markdown de la v0.11 preciso y sin alucinaciones."
layout: article
date: "2026-12-18"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["IA", "MCP", "Skills"]
cover: "/assets/images/blog/mcp-and-agent-skills.webp"
backLabel: "Volver al blog"
---

Los agentes de programación con IA suelen tropezar con los repositorios de documentación por dos motivos concretos: inventan sintaxis de configuración obsoleta a partir de su entrenamiento y hacen búsquedas ciegas con grep por decenas de archivos Markdown sin entender las rutas ni la navegación. Combinar **`docmd skills`** con **`docmd mcp`** resuelve ambos problemas de forma local y sin servicios externos.

## Paso 1: Instala Agent Skills acordes a tu versión

Ejecuta `docmd skills install` dentro de tu repositorio para escribir paquetes curados de instrucciones `SKILL.md` directamente en la carpeta de skills de tu agente (`.cursor/skills`, `.claude/skills`, `.agents/skills`, `.github/skills`, `.gemini/skills` o `.windsurf/skills`):

```bash
# Instala el paquete principal para crear sitios
npx @docmd/core skills install

# O instala juntos los paquetes de creación de sitios, redacción técnica y desarrollo de plugins/plantillas
npx @docmd/core skills install --all
```

Cada vez que actualices `@docmd/core`, ejecuta `npx @docmd/core skills update` para que las instrucciones de tu agente coincidan siempre con el esquema exacto de configuración, la sintaxis de contenedores (`/:::`) y las banderas CLI que tienes instaladas.

## Paso 2: Conecta el servidor MCP local por stdio

Mientras Agent Skills enseña a tu asistente *cómo* funciona `docmd`, el servidor integrado de Model Context Protocol (`docmd mcp`) proporciona a tu IDE herramientas en vivo de lectura y validación sobre tu espacio de trabajo real de documentación.

Añade `docmd` a la configuración MCP de Cursor, Claude Desktop o Windsurf:

```json "mcp.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your-docs-repo"
    }
  }
}
```

Ahora tu asistente puede consultar el índice de búsqueda de tu espacio de trabajo, inspeccionar los árboles de navegación, leer páginas específicas conservando el frontmatter y validar enlaces rotos antes de confirmar cambios.

## Qué cambia en el día a día al documentar

Con ambas piezas conectadas:

- Pedir *"Añade una página nueva de endpoint de API con diseño reference y una insignia POST"* genera un `docmd.config.json`, un `navigation.json` y una sintaxis canónica `/:::` válidos a la primera.
- Pedir *"Comprueba si se rompió algún enlace interno después de renombrar esta sección"* ejecuta una validación estructurada directamente sobre el grafo de tu espacio de trabajo en lugar de barridos frágiles con expresiones regulares.
- Todo se ejecuta localmente por stdio sin exponer nada a la red.

## Lecturas adicionales

- [Referencia de Agent Skills](../reference/skills.md)
- [Referencia del servidor MCP](../reference/mcp-server.md)
- [Doctor y auditoría de seguridad](../reference/doctor.md)
