---
title: "Referencia de la API"
description: "Referencia unificada de las API programáticas en Node.js de docmd, los SDK tipados de plugins y plantillas, las utilidades de runtime y las API de navegador."
type: reference
---

`docmd` expone API programáticas limpias y tipadas divididas en tres paquetes: `@docmd/core` para orquestar compilaciones y espacios de trabajo, `@docmd/api` para crear plugins y plantillas, y `@docmd/runtime` junto con el objeto global `window.docmd` en el navegador para extensiones en tiempo de ejecución.

![Ilustración de las capas de paquetes de API y SDK](/assets/images/docs/api-sdk-layers.webp){.size-large .align-centre}

## Superficies de la API

| Superficie | Paquete / global | Entorno | Propósito |
| :--- | :--- | :---: | :--- |
| **[API de compilación y espacios de trabajo](./build.md)** | `@docmd/core` | Node.js | Ejecutar compilaciones estáticas, exportaciones del Editor en vivo y espacios de trabajo multiproyecto desde scripts |
| **[SDK de plugins](./plugins.md)** | `@docmd/api` | SDK de desarrollo | Crear plugins tipados con `definePlugin()`, hooks del ciclo de vida, tareas en worker y acciones RPC |
| **[SDK de plantillas](./templates.md)** | `@docmd/api` | SDK de desarrollo | Crear plantillas personalizadas con `defineTemplate()`, slots de diseño EJS y paletas definidas por descriptor |
| **[Utilidades de Node y runtime](./node.md)** | `@docmd/runtime` | Node.js | Normalización de URL, cargador de plugins, despachador de acciones, herramientas de código fuente y registro de motores personalizados |
| **[API de navegador y eventos](./browser.md)** | `window.docmd` / `@docmd/live` | Navegador | Compilación `docmd.compile()` en cliente, RPC por WebSocket, modal universal `<dialog>` y eventos del ciclo de vida del DOM |

## Explora la API

::: grids
    ::: grid
        ::: tile "API de compilación y espacios de trabajo" url:"./build.md" icon:"hammer" description:"Funciones programáticas buildSite(), buildLive(), detectWorkspace() y defineConfig()." /:::
    :::
    ::: grid
        ::: tile "SDK de plugins" url:"./plugins.md" icon:"puzzle" description:"Hooks tipados de definePlugin(), recursos condicionales y recetas reales." /:::
    :::
    ::: grid
        ::: tile "SDK de plantillas" url:"./templates.md" icon:"layout-template" description:"Crea diseños personalizados con 12 slots sobrescribibles y paletteCss ligero." /:::
    :::
    ::: grid
        ::: tile "Utilidades de Node y runtime" url:"./node.md" icon:"server" description:"Utilidades de URL, despachadores de acciones, cargador de motores y herramientas fuente." /:::
    :::
    ::: grid
        ::: tile "API de navegador y eventos" url:"./browser.md" icon:"globe" description:"Compilación en el navegador, API de modal universal y eventos del ciclo de vida SPA." /:::
    :::
    ::: grid
        ::: tile "Contribución y configuración" url:"./contributing.md" icon:"git-pull-request" description:"Configura el desarrollo local del monorepo, controles de verificación y traducciones." /:::
    :::
:::
