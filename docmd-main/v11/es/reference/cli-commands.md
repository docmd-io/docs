---
title: "Comandos CLI"
description: "Referencia completa de los 14 comandos de la CLI de docmd, opciones globales, banderas de caché de compilación, diagnósticos y gestión de Agent Skills."
type: reference
---

Ejecuta `docmd` con `npx @docmd/core <comando>` (o `docmd <comando>` si está instalado local o globalmente). Los 14 comandos comparten un conjunto coherente de banderas globales y detectan automáticamente `docmd.config.jsonc`, `docmd.config.json`, `docmd.config.ts` o `docmd.config.js`.

## Resumen de comandos

| Comando | Propósito |
| :--- | :--- |
| `init` | Genera la estructura inicial de un nuevo proyecto de documentación v0.11 |
| `dev` | Inicia el servidor de desarrollo local con recarga en caliente |
| `build` | Compila la salida estática de producción en `./site/` |
| `serve` | Compila una vez y sirve HTTP de producción + `/mcp` y acciones opcionales |
| `live` | Lanza o exporta el estudio del editor en vivo en el navegador |
| `doctor` | Audita configuraciones, enlaces, motores, plugins y seguridad estática (`lite-audit`) |
| `skills` | Instala, actualiza, consulta o elimina Agent Skills de IA (`@docmd/skills`) |
| `validate` | Valida archivos Markdown, enlaces relativos y referencias `src` |
| `migrate` | Migra desde 20 plataformas o actualiza configuraciones heredadas (`--upgrade`) |
| `deploy` | Genera configuraciones de despliegue (Cloudflare, GitHub Pages, Vercel, Netlify, Docker, NGINX, Caddy) |
| `add` / `remove` | Instala o elimina paquetes oficiales `@docmd/plugin-*` y `@docmd/template-*` |
| `mcp` | Inicia el servidor local del Model Context Protocol (MCP) por `stdio` |
| `stop` | Detiene procesos en segundo plano de `docmd dev` o `docmd serve` |

## Opciones globales

| Bandera | Descripción |
| :--- | :--- |
| `-c, --config <path>` | Ruta al archivo de configuración (se detecta automáticamente si se omite) |
| `--cwd <dir>` | Ejecuta el comando en un directorio de trabajo específico |
| `--strict` | Trata advertencias y alertas de validación como errores fatales |
| `-V, --verbose` | Muestra diagnósticos detallados de compilación, motor e instalador |
| `--json` | Emite salida JSON legible por máquina (`doctor`, `validate`) |
| `-v, --version` | Imprime la versión activa de `@docmd/core` |
| `-h, --help` | Muestra la ayuda del comando |

## Inicializar un proyecto

```bash
npx @docmd/core init [-y | --yes] [--force]
```

Crea `docmd.config.json` (con `$schema`, `template`, `theme` y `cloud` en el nivel superior), `docs/index.md`, `.gitignore` y los scripts en `package.json`. Pasa `-y` para aceptar los valores predeterminados sin interacción o `--force` para sobrescribir archivos existentes.

## Servidor de desarrollo

```bash
npx @docmd/core dev [-p, --port 3000] [--host 127.0.0.1] [--no-open] [--strict]
```

Compila tu sitio (o espacio de trabajo), observa los archivos para recompilaciones incrementales, abre una vista previa en el navegador y busca automáticamente otro puerto si el `3000` está ocupado.

## Compilación de producción

```bash
npx @docmd/core build [--offline] [--no-cache] [--force] [--strict]
```

Compila HTML, CSS y JS optimizados, índices de búsqueda, `llms.txt`, `sitemap.xml`, fuentes RSS y paquetes OKF en `./site/`. Aprovecha automáticamente la caché incremental de `.docmd/`; pasa `--no-cache` o `--force` para forzar una compilación limpia en frío, o `--offline` para empaquetar Mermaid y recursos locales sin llamadas a CDNs externas.

## Servidor de producción

```bash
npx @docmd/core serve [-p, --port 3000] [--host 127.0.0.1]
```

Compila una vez para producción y sirve archivos estáticos junto con `/healthz`, acciones opcionales de plugins por WebSocket (`threads`) y endpoints HTTP opcionales de MCP. Consulta [Servidor de producción](../deployment/docmd-serve.md).

## Editor en vivo

```bash
npx @docmd/core live [--build-only]
```

Instala automáticamente `@docmd/live` bajo demanda y lanza el editor en vivo de panel dividido en el navegador. Pasa `--build-only` para generar un paquete estático independiente del editor listo para alojar. Consulta [Editor en vivo](./live-api.md).

## Doctor y auditoría de seguridad

```bash
npx @docmd/core doctor [--fix] [--json]
```

Ejecuta diagnósticos conscientes del espacio de trabajo sobre esquemas de configuración, enlaces internos, anclas de encabezados, recursos locales, motores, plugins y las comprobaciones integradas de seguridad y privacidad estática de `lite-audit`. Consulta [Doctor y auditoría de seguridad](./doctor.md).

## Agent Skills

```bash
npx @docmd/core skills [install | update | status | remove] [--global] [--dev] [--all] [--target <dir>]
```

Instala o sincroniza `@docmd/skills` (`docmd-skills`, `docmd-writer`, `docmd-dev`) en `.agents/skills`, `.cursor/skills`, `.claude/skills`, `.github/skills`, `.gemini/skills` o `.windsurf/skills`. Consulta [Agent Skills](./skills.md).

## Validar contenido

```bash
npx @docmd/core validate [--strict] [--json]
```

Comprueba el frontmatter de Markdown, los enlaces relativos, las anclas de encabezados y las referencias de archivos `src` en contenedores sin ejecutar una compilación completa del sitio.

## Migrar y actualizar

```bash
npx @docmd/core migrate [--auto | --from <platform> | --upgrade] [--dry-run]
```

Migra documentación desde 20 plataformas (`--docusaurus`, `--mkdocs`, `--vitepress`, `--starlight`, `--mintlify`, `--gitbook`, `--nextra`, `--fumadocs` y 12 más) o actualiza configuraciones heredadas de `docmd` (`--upgrade`). Consulta la [Guía de migración](../migration/index.md).

## Generar configuraciones de despliegue

```bash
npx @docmd/core deploy [--cloudflare | --github-pages | --vercel | --netlify | --docker | --nginx | --caddy] [--force]
```

Genera manifiestos de despliegue listos para usar, flujos de trabajo de CI (incluyendo cachés de `.docmd` y modelos semánticos) y redirecciones en el edge. Consulta [Deployer](../deployment/deployer.md).

## Gestionar plugins y plantillas

```bash
npx @docmd/core add <name>
npx @docmd/core remove <name>
```

Instala o elimina paquetes oficiales `@docmd/plugin-*` y `@docmd/template-*` y actualiza `docmd.config.json` automáticamente.

## Servidor MCP

```bash
npx @docmd/core mcp
```

Ejecuta un servidor local del Model Context Protocol por `stdio` para que los IDEs y asistentes de IA puedan buscar, leer y validar tu documentación directamente. Consulta [Servidor MCP](./mcp-server.md).

## Detener servidores en segundo plano

```bash
npx @docmd/core stop [-p, --port <number>] [--force]
```

Detiene limpiamente procesos activos de `docmd dev` o `docmd serve`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Doctor y auditoría de seguridad" url:"./doctor.md" icon:"shield-check" description:"Guía detallada de las comprobaciones de docmd doctor y las reglas de seguridad de lite-audit." /:::
    :::
    ::: grid
        ::: tile "Agent Skills" url:"./skills.md" icon:"bot" description:"Instala skills oficiales de docmd para Cursor, Claude, Copilot y Antigravity." /:::
    :::
    ::: grid
        ::: tile "API de compilación y espacios de trabajo" url:"../api/build.md" icon:"code-2" description:"Invoca compilaciones de docmd de forma programática desde scripts de Node.js." /:::
    :::
:::
