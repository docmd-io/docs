---
title: "Instalación"
description: "Ejecuta docmd sin instalación previa con npx @docmd/core, instálalo de forma local o global en Node.js 20+, o ejecútalo mediante Docker y paquetes para navegador."
type: guide
---

Puedes ejecutar `docmd` de inmediato con `npx @docmd/core dev` sin instalar nada de forma permanente, o instalar `@docmd/core` localmente en un repositorio o de forma global en **Node.js 20+**. El motor predeterminado de JavaScript no requiere Python, Ruby ni herramientas de compilación nativa.

## Instalación local

Instalar `@docmd/core` como dependencia de desarrollo fija la versión del compilador dentro de tu repositorio para que cada colaborador y entorno CI obtenga compilaciones idénticas.

::: code-group
```bash [npm]
npm install -D @docmd/core
npx docmd init
```
```bash [pnpm]
pnpm add -D @docmd/core
pnpm exec docmd init
```
```bash [yarn]
yarn add -D @docmd/core
yarn docmd init
```
```bash [Bun]
bun add -D @docmd/core
bunx docmd init
```
:::

::: callout tip "Scripts de paquete" icon:sparkles
Añade `"docs:dev": "docmd dev"` y `"docs:build": "docmd build"` a tu `package.json` para que tu equipo pueda compilar sin anteponer `npx`.
:::

## Instalación global

Instala `@docmd/core` de forma global para ejecutar `docmd` en cualquier directorio sin añadir un `package.json`.

::: code-group
```bash [npm]
npm install -g @docmd/core
```
```bash [pnpm]
pnpm add -g @docmd/core
```
```bash [yarn]
yarn global add @docmd/core
```
```bash [Bun]
bun add -g @docmd/core
```
:::

Una vez instalado, invoca `docmd` directamente:

```bash
docmd dev
docmd build
docmd doctor
```

## Imagen Docker

Ejecuta `docmd` sin instalar Node.js en local usando la imagen oficial multiarquitectura (`linux/amd64` y `linux/arm64`):

```bash
docker pull ghcr.io/docmd-io/docmd:latest
docker run --rm -v "$(pwd)/docs:/docs" -v "$(pwd)/site:/site" ghcr.io/docmd-io/docmd:latest build
```

Consulta la [Guía de despliegue con Docker](../deployment/docker.md) para ver configuraciones de Docker Compose y servidores de producción.

## Paquete para navegador

Carga el analizador isomórfico directamente en una aplicación web a través de CDN al crear editores en vivo, vistas previas de CMS o paneles integrados de documentación:

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

Para el uso de `docmd.compile()` y eventos del DOM, consulta la [API del navegador y eventos](../api/browser.md).

## Solución de problemas

### Errores de permisos en macOS y Linux

Evita ejecutar instalaciones globales con `sudo`. Si npm muestra errores de permisos `EACCES`, instala Node.js mediante un gestor de versiones como [nvm](https://github.com/nvm-sh/nvm) o [fnm](https://github.com/Schniz/fnm).

### Política de ejecución de PowerShell en Windows

Si Windows bloquea la ejecución del script `docmd` en PowerShell, abre PowerShell como Administrador y permite scripts locales firmados para tu usuario:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Relacionado

::: grids
    ::: grid
        ::: tile "Inicio rápido" url:"./quick-start.md" icon:"rocket" description:"Previsualiza y compila tu primer sitio en menos de un minuto." /:::
    :::
    ::: grid
        ::: tile "Comandos CLI" url:"../reference/cli-commands.md" icon:"terminal" description:"Referencia completa de los 14 comandos CLI y sus opciones." /:::
    :::
:::
