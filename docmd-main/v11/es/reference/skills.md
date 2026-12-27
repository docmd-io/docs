---
title: "Agent Skills"
description: "Carga las Agent Skills oficiales de docmd e inicia Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, Windsurf o Antigravity en un solo comando."
type: guide
---

Instala las **Agent Skills** oficiales de `docmd` (paquetes de instrucciones `SKILL.md`) e inicia tu agente de programación de IA en un solo comando usando `npx docmd-skills` (funciona de forma independiente, incluso antes de instalar `@docmd/core`) o `npx @docmd/core`.

![Ilustración del flujo de trabajo con MCP y Agent Skills](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## Inicia un agente en un solo comando

Ejecuta `npx docmd-skills` con la bandera de tu agente para instalar las skills de `docmd` directamente en el directorio de ese agente e iniciarlo al instante:

```bash
# Instala las skills de docmd e inicia tu agente de programación
npx docmd-skills --claude

# Inicia con tu propia tarea inicial
npx docmd-skills --claude "Configura la documentación con docmd para este repositorio"

# Inicia una sesión en blanco sin prompt inicial
npx docmd-skills --claude --raw
```

Banderas de agente predefinidas (funcionan tanto con `npx docmd-skills` como con `npx @docmd/core`):

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

| Bandera | Agente | Directorio destino de skills | Comportamiento |
| :--- | :--- | :--- | :--- |
| `--claude` | Claude Code | `.claude/skills` | Instala las skills e inicia `claude` |
| `--codex` | OpenAI Codex CLI | `.agents/skills` | Instala las skills e inicia `codex` |
| `--gemini` | Gemini CLI | `.gemini/skills` | Instala las skills e inicia `gemini` |
| `--opencode` | OpenCode | `.agents/skills` | Instala las skills e inicia `opencode` |
| `--copilot` | GitHub Copilot | `.github/skills` | Instala las skills e inicia `copilot` |
| `--cursor` | Cursor | `.cursor/skills` | Instala las skills listas para Cursor |
| `--windsurf` | Windsurf | `.windsurf/skills` | Instala las skills listas para Windsurf |
| `--antigravity` | Antigravity | `.agents/skills` | Instala las skills listas para Antigravity |

Pasa `--no-launch` (o `--install-only`) junto con cualquier bandera de agente de terminal para instalar las skills sin iniciar la CLI.

## Usar otro agente de IA

Si tu agente de programación no aparece arriba, `docmd-skills` sigue el estándar abierto **Agent Skills** (`.agents/skills`) y admite cualquier directorio personalizado:

```bash
# Detecta carpetas de agentes existentes automáticamente o instala en .agents/skills
npx docmd-skills

# Instala en cualquier directorio personalizado de skills de agente
npx docmd-skills ./path/to/your-agent/skills

# Instala de forma global para todos tus repositorios
npx docmd-skills install --global
```

También puedes conectar cualquier IDE compatible con MCP directamente a las skills y la documentación en vivo de `docmd` mediante `npx @docmd/core mcp` (`docmd://skills/*`).

## Paquetes de skills incluidos

| Paquete | Bandera / filtro | Propósito |
| :--- | :--- | :--- |
| **`docmd-skills`** *(por defecto)* | `user` / `site` | Instalación de `docmd`, redacción de `docmd.config.json`, diseños, contenedores (`/:::`), Cloud Relay, espacios de trabajo y despliegues |
| **`docmd-writer`** *(por defecto)* | `writer` | Estructura de documentación, estilo claro, jerarquía de TOC y patrones de escritura legibles para IA |
| **`docmd-dev`** | `--dev` / `dev` | Extensión de `docmd` con plugins personalizados (`definePlugin`), plantillas (`defineTemplate`) y tareas de motor |

## Comandos y banderas

| Comando | Descripción |
| :--- | :--- |
| `npx docmd-skills --<agent> [prompt]` | Instala las skills para ese agente y lo inicia (con una tarea inicial opcional) |
| `npx docmd-skills --<agent> --raw` | Instala las skills y abre una sesión interactiva en blanco |
| `npx docmd-skills --<agent> --no-launch` | Instala las skills para ese agente sin iniciar su CLI |
| `npx docmd-skills install [dir]` | Detecta directorios locales de agentes automáticamente o instala en `[dir]` |
| `npx docmd-skills install --global` | Instala en los directorios globales de agentes del usuario (`~/.claude`, `~/.agents`, etc.) |
| `npx docmd-skills install --all` | Instala los tres paquetes (`docmd-skills`, `docmd-writer`, `docmd-dev`) |
| `npx docmd-skills status` | Muestra los directorios de agentes detectados y las versiones de skills instaladas |
| `npx docmd-skills remove [dir]` | Elimina limpiamente los directorios de skills de `docmd` instalados |

Todos los comandos anteriores también funcionan a través de `npx @docmd/core skills ...` o con los atajos de primer nivel `npx @docmd/core --claude` / `--codex` / `--gemini`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Servidor MCP" url:"./mcp-server.md" icon:"terminal" description:"Combina Agent Skills con docmd mcp para que los IDEs puedan consultar y validar la documentación en vivo." /:::
    :::
    ::: grid
        ::: tile "Guía del blog sobre MCP y Agent Skills" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"Flujo práctico para conectar Cursor y Claude con tu repositorio de documentación." /:::
    :::
:::
