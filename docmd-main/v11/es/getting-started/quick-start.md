---
title: "Inicio rápido"
description: "Crea un sitio web de documentación estática a partir de cualquier carpeta de archivos Markdown en menos de un minuto usando npx @docmd/core dev sin configuración previa."
keywords: ["crear documentacion desde markdown", "inicio rapido", "documentacion sin configuracion", "docmd cli"]
type: guide
---

Para convertir cualquier carpeta de archivos Markdown (`.md`) en un sitio de documentación en vivo con búsqueda, modo oscuro y barra lateral de navegación, ejecuta `npx @docmd/core dev` en Node.js 20+. No hace falta archivo de configuración, instalación de React ni empaquetador; ejecuta `npx @docmd/core build` para compilar HTML estático en `site/` listo para GitHub Pages, Cloudflare Pages, Netlify, Vercel o cualquier alojamiento estático.

## Iniciar una vista previa sin configuración

Ejecuta el servidor de desarrollo dentro de un directorio con archivos `.md`:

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

Tu sitio se abre en `http://127.0.0.1:3000`. Si el puerto `3000` está ocupado, `docmd` elige automáticamente el siguiente puerto libre. Pasa `--no-open` para evitar abrir una pestaña del navegador.

En una ejecución sin configuración, `docmd` resuelve estos elementos de forma automática:

- **Directorio fuente**: detecta `docs/`, `src/docs/`, `documentation/`, `content/` o archivos `.md` en la raíz
- **Navegación lateral**: construye un árbol anidado a partir de la jerarquía de carpetas
- **Títulos de página**: lee `title` del frontmatter YAML o toma el primer encabezado `H1`
- **Índice de búsqueda**: genera un índice sin conexión con MiniSearch para todas las páginas
- **Caché incremental**: guarda el estado de compilación en `.docmd/` para recompilaciones rápidas al guardar

## Crear la base de un proyecto configurado

Para generar una carpeta inicial `docs/`, un `.gitignore` y un archivo tipado `docmd.config.json` (con las claves `$schema`, `template`, `theme` y `cloud`), ejecuta `init`:

::: code-group
```bash [npm]
npx @docmd/core init
```
```bash [pnpm]
pnpm dlx @docmd/core init
```
```bash [yarn]
yarn dlx @docmd/core init
```
```bash [Bun]
bunx @docmd/core init
```
:::

Pasa `-y` para aceptar los valores por defecto sin preguntas interactivas, o `--force` para sobrescribir una estructura existente.

## Compilar y verificar para producción

Compila tu Markdown en un sitio estático dentro de `./site/` y luego ejecuta `doctor` para verificar enlaces, configuración y encabezados estáticos de seguridad:

::: code-group
```bash [npm]
npx @docmd/core build && npx @docmd/core doctor
```
```bash [pnpm]
pnpm dlx @docmd/core build && pnpm dlx @docmd/core doctor
```
```bash [yarn]
yarn dlx @docmd/core build && yarn dlx @docmd/core doctor
```
```bash [Bun]
bunx @docmd/core build && bunx @docmd/core doctor
```
:::

Despliega `./site/` en GitHub Pages, Cloudflare Pages, Vercel, Netlify o cualquier alojamiento de archivos estáticos.

## Relacionado

::: grids
    ::: grid
        ::: tile "Instalación" url:"./installation.md" icon:"download" description:"Instala de forma local, global, mediante Docker o en el navegador." /:::
    :::
    ::: grid
        ::: tile "Estructura del proyecto" url:"./project-structure.md" icon:"folder-tree" description:"Descubre cómo las carpetas y los archivos se convierten en URLs limpias." /:::
    :::
    ::: grid
        ::: tile "Descripción general de configuración" url:"../configuration/index.md" icon:"settings" description:"Personaliza plantillas, navegación, complementos y Cloud Relay." /:::
    :::
:::
