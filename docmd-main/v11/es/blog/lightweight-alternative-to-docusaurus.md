---
title: "Una alternativa ligera a Docusaurus sin React ni Webpack"
description: "Compara Docusaurus y docmd en velocidad de compilación, tamaño del JavaScript en cliente, mantenimiento de dependencias, búsqueda y soporte de IA, además de cuándo Docusaurus sigue siendo mejor opción."
layout: article
date: "2026-12-23"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["Comparativa", "Docusaurus", "Rendimiento"]
cover: "/assets/images/blog/lightweight-alternative-to-docusaurus.webp"
backLabel: "Volver al blog"
---

Docusaurus es una opción sólida cuando tu documentación incrusta componentes interactivos de React directamente desde tu producto. Sin embargo, para la mayoría de librerías, CLI y API de backend cuya documentación consiste en Markdown, tablas, bloques de código y especificaciones OpenAPI, mantener React, Webpack y cientos de megabytes en `node_modules` añade fricción constante en cada actualización y obliga a enviar un paquete completo de hidratación SPA a cada lector.

`docmd` es un compilador de documentación estática en Markdown de código abierto (MIT) creado justo para ese escenario: salida HTML estática pura, ~9 KB de JavaScript de cliente comprimido con gzip, cero frameworks frontend en ejecución y búsqueda, `llms.txt`, paquetes OKF y soporte MCP integrados.

## Diferencias arquitectónicas de un vistazo

| Dimensión | docmd v0.11 | Docusaurus v3 |
| :--- | :--- | :--- |
| **Modelo de salida** | HTML estático + CSS + ~9 KB de JS puro (gzip) | HTML prerrenderizado hidratado en una SPA de React |
| **Inicio sin configuración** | `npx @docmd/core dev` sobre cualquier carpeta `.md` | Requiere scaffolding de `create-docusaurus` y configuración |
| **Compilación en frío (112 páginas)** | Menos de un segundo (~0,72 s) | Compilación de varios segundos con Webpack/Rspack |
| **Recompilación incremental** | Milisegundos gracias a la caché `.docmd/` | HMR / recompilación del bundler |
| **Búsqueda de texto completo sin conexión** | MiniSearch integrado (sin backend) | Requiere Algolia DocSearch o plugin de terceros |
| **Búsqueda semántica vectorial sin conexión** | Integrada opcional (`docmd-search`, ONNX Int8) | No integrada |
| **Salidas para IA (`llms.txt`, OKF, MCP)** | Integradas por defecto | Plugins comunitarios |
| **Espacios de trabajo multirrepositorio** | Manifiesto raíz `workspace` integrado | Configuración de plugins multiinstancia |
| **Compatibilidad con avisos (admonitions)** | Nativa para `:::tip`, `:::warning`, `:::note`, `:::caution` | Nativa |

## Por qué quitar React de la documentación estática marca la diferencia

1. **CI y contribución más rápidos:** quienes solo corrigen una errata en un archivo `.md` no tienen que esperar un grafo de compilación de Webpack ni resolver conflictos de peer dependencies de React tras subir de versión de Node.js LTS.
2. **Carga inicial instantánea y portabilidad sin conexión:** las páginas HTML estáticas funcionan en redes móviles lentas, en intranets corporativas aisladas e incluso desde URL locales `file://` sin bloqueos de hidratación.
3. **Búsqueda e ingesta de IA predecibles:** cada página compila HTML semántico limpio junto con `search-index.json`, `llms.txt` y `llms-full.txt` en la misma pasada, sin tener que encadenar cuatro pasos de compilación distintos.

## Cuándo Docusaurus sigue siendo la elección correcta

Conviene ser realista con tus requisitos antes de cambiar. Quédate con Docusaurus (o VitePress / Starlight) si:

- Tus páginas de documentación importan widgets interactivos con estado de React directamente desde el monorepo principal de tu frontend.
- Dependes en gran medida de swizzling personalizado de temas en React o de árboles JSX complejos en MDX más allá de los contenedores interactivos habituales.

Si el 95 % de tus páginas son guías en Markdown, tablas de API, especificaciones OpenAPI, pestañas, avisos, diagramas y fragmentos de código, un compilador estático elimina toda una capa de mantenimiento sin renunciar a la calidad del diseño.

## Previsualiza una migración sin tocar tus archivos

Puedes probar cómo se ve tu repositorio actual de Docusaurus en `docmd` en menos de dos minutos sin sobrescribir tu configuración original:

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

`docmd migrate` convierte `docusaurus.config.js`, `sidebars.js`, el frontmatter y los directorios versionados en `docmd.config.json` y `navigation.json`, manteniendo funcionando de serie tus bloques existentes `:::note`, `:::tip`, `:::warning` y `:::caution`.

## Lecturas adicionales

- Recorrido paso a paso: [Cómo migrar un sitio de Docusaurus a docmd en menos de 10 minutos](./migrating-from-docusaurus.md)
- Matriz completa lado a lado: [Comparativa de frameworks](../comparison.md)
- CLI automatizada para 20 plataformas: [Guía de migración](../migration/index.md)
