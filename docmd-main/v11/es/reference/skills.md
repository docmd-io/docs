---
title: "Agent Skills"
description: "Instala y sincroniza las Agent Skills oficiales de docmd en Cursor, Claude Code, GitHub Copilot, Antigravity y Windsurf con docmd skills."
type: reference
---

`docmd skills` (impulsado por `@docmd/skills`) instala **Agent Skills** curadas y ajustadas a tu versión (paquetes de instrucciones `SKILL.md`) directamente en tu repositorio o directorio personal, para que los agentes de programación generen configuraciones, contenedores, plugins y plantillas de `docmd` v0.11 con precisión y sin inventar sintaxis obsoleta.

![Ilustración del flujo de trabajo con MCP y Agent Skills](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## Instalación rápida

```bash
# Detecta automáticamente la carpeta de skills de tu IDE e instala el paquete principal de redacción de sitios
npx @docmd/core skills install

# Instala de forma global para todos tus proyectos
npx @docmd/core skills install --global

# Instala todos los paquetes (creación de sitios, redacción técnica y desarrollo del framework)
npx @docmd/core skills install --all
```

El comando independiente `npx docmd-skills` (`v2.0.0+`) delega directamente en `@docmd/skills` con subcomandos y banderas idénticos.

## Paquetes de skills incluidos

| Paquete | Bandera / filtro | Propósito |
| :--- | :--- | :--- |
| **`docmd-skills`** *(por defecto)* | `user` / `site` | Redacción de `docmd.config.json`, diseños, contenedores (`/:::`), Cloud Relay, espacios de trabajo y despliegues |
| **`docmd-writer`** | `writer` | Estructura de documentación técnica, estilo claro, jerarquía de TOC y patrones de escritura legibles para IA |
| **`docmd-dev`** | `--dev` / `dev` | Extensión de `docmd` con plugins personalizados (`definePlugin`), plantillas (`defineTemplate`) y tareas de motor |

## Directorios de agentes detectados automáticamente

Cuando omites `--target`, `docmd skills install` detecta automáticamente las carpetas de agentes existentes:

- `.agents/skills`
- `.claude/skills`
- `.cursor/skills`
- `.github/skills`
- `.gemini/skills`
- `.windsurf/skills`

Sobrescribe el destino explícitamente con `--target <path>` (alias `-t`, `--dir`).

## Subcomandos y banderas

| Comando | Descripción |
| :--- | :--- |
| `docmd skills install [dir]` | Instala los paquetes de skills seleccionados en el directorio detectado o indicado |
| `docmd skills update` / `sync` | Actualiza las skills instaladas para que coincidan con tu versión activa de `@docmd/core` |
| `docmd skills status` | Informa qué paquetes de skills y qué versiones están instalados actualmente |
| `docmd skills remove` / `uninstall` | Elimina limpiamente los directorios de skills de `docmd` instalados |

## Relacionado

::: grids
    ::: grid
        ::: tile "Servidor MCP" url:"./mcp-server.md" icon:"terminal" description:"Combina Agent Skills con docmd mcp para que los IDEs puedan consultar y validar la documentación en vivo." /:::
    :::
    ::: grid
        ::: tile "Guía del blog sobre MCP y Agent Skills" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"Flujo práctico para conectar Cursor y Claude con tu repositorio de documentación." /:::
    :::
:::
