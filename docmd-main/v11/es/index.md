---
title: "Documentación de docmd - Compilador Markdown de código abierto"
description: "Compilador Markdown de código abierto que genera documentación HTML estática, búsqueda por palabras clave y vectorial sin conexión, llms.txt, paquetes OKF y un servidor MCP local en un solo comando."
keywords: ["generador de documentacion markdown", "sitio de documentacion estatica", "generador llms.txt", "servidor mcp documentacion", "busqueda offline documentacion", "docmd"]
titleAppend: false
type: landing
---

![Compilador de documentación docmd](/assets/images/docs/docmd-hero.webp){.size-large .align-centre}

# docmd

`docmd` es un compilador de documentación Markdown de código abierto (MIT) para Node.js 20+. Apúntalo a cualquier carpeta de archivos `.md` con `npx @docmd/core dev` para generar un sitio de documentación HTML estático ultrarrápido (sin entorno React ni Vue en cliente), búsqueda por palabras clave y vectorial sin conexión, `llms.txt`, paquetes Open Knowledge Format (OKF) y un servidor MCP local para tu IDE desde una sola fuente.

::: button "Inicio rápido" url:"./getting-started/quick-start.md" icon:"rocket" /::: ::: button "Referencia de API" url:"./api/index.md" icon:"code-2" /::: ::: button "GitHub" url:"https://github.com/docmd-io/docmd" color:"#24292e" icon:"github" /:::

## Empieza con un solo comando

Ejecuta `docmd` en cualquier directorio que contenga archivos Markdown. El compilador detecta tus páginas, construye la barra lateral de navegación e indexa la búsqueda automáticamente.

::: code-group
```bash [npm]
npx @docmd/core dev
```
```bash [pnpm]
pnpm dlx @docmd/core dev
```
```bash [yarn]
yarn dlx @docmd/core dev
```
```bash [Bun]
bunx @docmd/core dev
```
:::

## O deja que tu agente de programación de IA lo configure

Carga las skills oficiales de `docmd` e inicia tu agente en un solo comando (funciona incluso antes de instalar `@docmd/core`):

```bash
npx docmd-skills --claude
```

Banderas de agente predefinidas (o ejecuta `npx docmd-skills` para cualquier otro agente):

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

Consulta la [guía de Agent Skills](./reference/skills.md) para ver prompts iniciales personalizados, `--raw`, instalaciones globales y la configuración de MCP.

## Capacidades principales

Todas las funciones esenciales de documentación vienen integradas de serie. Añade complementos o cambia de motor de ejecución solo cuando tu proyecto lo necesite.

::: grids
    ::: grid
        ::: tile "Sin configuración y motores" url:"./engines/index.md" icon:"rocket" description:"Empieza con un comando con caché incremental en .docmd/, navegación SPA y motores de ejecución en JavaScript, Rust o Python." /:::
    :::
    ::: grid
        ::: tile "Diseños y blog integrado" url:"./layouts/index.md" icon:"layout-template" description:"Alterna por página entre los diseños doc, article, landing, referencia de API y blank con canales RSS 2.0 automáticos." /:::
    :::
    ::: grid
        ::: tile "Búsqueda sin conexión y semántica" url:"./plugins/search.md" icon:"search" description:"Búsqueda de texto completo en cliente con MiniSearch por defecto, más búsqueda vectorial local Int8 opcional con Arctic-XS y Granite Multilingual." /:::
    :::
    ::: grid
        ::: tile "Asistente de IA, MCP y OKF" url:"./configuration/cloud.md" icon:"sparkles" description:"Chat RAG fundamentado mediante Cloud Relay o BYOK, además de llms.txt automático, grafos Open Knowledge Format, Agent Skills y MCP local." /:::
    :::
    ::: grid
        ::: tile "Espacios de trabajo, versiones e i18n" url:"./configuration/workspaces.md" icon:"layers" description:"Compila múltiples repositorios, versiones e idiomas en una sola compilación unificada con recursos compartidos y respaldos seguros." /:::
    :::
    ::: grid
        ::: tile "Doctor, seguridad y APIs" url:"./reference/doctor.md" icon:"shield-check" description:"Comprobaciones integradas de seguridad y enlaces con lite-audit junto a SDKs tipados para complementos, plantillas, Node y navegador." /:::
    :::
:::

## Próximos pasos

::: grids
    ::: grid
        ::: tile "Inicio rápido" url:"./getting-started/quick-start.md" icon:"play" description:"Ejecuta tu primera vista previa local y compilación de producción en menos de un minuto." /:::
    :::
    ::: grid
        ::: tile "Explorar contenedores" url:"./content/containers/index.md" icon:"blocks" description:"Usa avisos, grupos de código sincronizados, diferencias, árboles de archivos, parámetros de API e iconos en línea directamente en Markdown." /:::
    :::
    ::: grid
        ::: tile "Explorar plantillas" url:"./theming/templates.md" icon:"palette" description:"Compara las plantillas Default, Classic y Summer con paletas de colores seleccionadas y ajustes tipográficos." /:::
    :::
:::
