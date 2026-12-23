---
title: "Cómo crear un sitio de documentación desde Markdown en menos de dos minutos"
description: "Convierte cualquier carpeta de archivos Markdown (.md) en un sitio web de documentación HTML estático con búsqueda sin conexión, modo oscuro y llms.txt con un solo comando (npx @docmd/core dev)."
layout: article
date: "2026-12-23"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["Primeros pasos", "Markdown", "Sitio estático"]
cover: "/assets/images/blog/create-documentation-from-markdown.webp"
backLabel: "Volver al blog"
---

Si ya tienes un `README.md` o una carpeta con archivos `.md` y necesitas un sitio de documentación con buscador, no hace falta aprender React, configurar Webpack ni mantener un tema complejo. Con Node.js 20+ instalado, ejecutar `npx @docmd/core dev` dentro de tu repositorio compila al instante tus archivos Markdown en un sitio local con barra lateral, modo oscuro, resaltado de sintaxis y búsqueda de texto completo sin conexión.

## 1. Previsualiza tus archivos Markdown existentes sin configuración

Abre una terminal dentro de cualquier repositorio que tenga archivos Markdown (`docs/`, `content/` o incluso archivos `.md` en la raíz) y ejecuta:

```bash
npx @docmd/core dev
```

`docmd` explora tu carpeta de Markdown, extrae los títulos de cada página del frontmatter o de los encabezados `# H1`, genera una barra lateral anidada a partir de tus directorios, indexa todas las páginas con MiniSearch y abre `http://127.0.0.1:3000`. Al editar cualquier archivo `.md`, la vista previa se actualiza en vivo.

## 2. Organiza una carpeta `docs/` limpia

Puedes trabajar sin configuración indefinidamente, o generar una estructura inicial y un `docmd.config.json` cuando quieras personalizar la marca o el orden de la barra lateral:

```bash
npx @docmd/core init
```

Una estructura inicial fácil de mantener solo necesita cuatro archivos:

::: filetree "Repositorio inicial de documentación"
my-project/
  docs/
    index.md # Resumen e instalación en un comando
    quick-start.md # Primer ejemplo funcional
    configuration.md # Opciones y variables de entorno
    troubleshooting.md # Errores frecuentes y soluciones
  **docmd.config.json**
:::

Usa nombres de archivo en minúsculas separados por guiones (`quick-start.md`) para que las URL sean legibles (`/quick-start/`), y añade un `title` y una `description` breves en el frontmatter YAML al principio de cada página:

````markdown "docs/quick-start.md"
---
title: "Quick Start"
description: "Install my-tool and run your first command in 60 seconds."
---

Install the package with npm and run the CLI:

```bash
npm install my-tool
npx my-tool start
```
````

## 3. Añade bloques estructurados de interfaz sin escribir HTML

El Markdown estándar resuelve encabezados, listas, tablas y bloques de código. Cuando una página necesita avisos, pestañas de gestores de paquetes o pasos numerados, usa los contenedores integrados de `docmd` directamente dentro de los archivos `.md`:

````markdown
::: callout tip "Versión de Node.js"
Este paquete requiere Node.js 20 o superior.
::: /callout

::: code-group
```bash [npm]
npm install my-tool
```
```bash [pnpm]
pnpm add my-tool
```
:::
````

## 4. Compila HTML estático y comprueba si hay enlaces rotos

Cuando estés listo para publicar, compila el sitio de producción y ejecuta el diagnóstico integrado:

```bash
npx @docmd/core build
npx @docmd/core doctor
```

`docmd build` genera HTML estático puro, CSS, JavaScript mínimo sin frameworks (~9 KB comprimido con gzip), un índice de búsqueda sin conexión (`search-index.json`), `sitemap.xml`, `llms.txt` y un paquete Open Knowledge Format (`okf/`) dentro de `./site/`. `docmd doctor` verifica enlaces internos rotos, imágenes faltantes, claves de configuración inválidas y problemas de seguridad estática antes del despliegue.

## 5. Despliega en cualquier alojamiento de archivos estáticos

Como `./site/` contiene archivos estáticos puros sin necesidad de servidor en ejecución, puedes publicarlo gratis en GitHub Pages, Cloudflare Pages, Netlify o Vercel, o servirlo directamente detrás de NGINX, Caddy o Docker:

- **Cloudflare Pages / Netlify / Vercel**: configura el comando de compilación como `npx @docmd/core build` y el directorio de salida como `site`.
- **GitHub Pages**: añade la [GitHub Action oficial](../deployment/github-action.md) para publicar con cada push a `main`.

## Siguientes pasos

- Sigue la [guía completa de inicio rápido](../getting-started/quick-start.md) y los [valores por defecto sin configuración](../configuration/zero-config.md).
- Personaliza colores y tipografía en [Apariencia y marca](../theming/index.md).
- Expón tu nueva documentación directamente a Cursor o Claude Code con el [servidor MCP](../reference/mcp-server.md).
