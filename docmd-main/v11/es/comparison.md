---
title: "Comparativa de frameworks"
description: "Compara docmd v0.11 frente a Docusaurus, VitePress, MkDocs Material, Astro Starlight y Mintlify en peso en cliente, velocidad de compilación, búsqueda sin conexión y soporte para IA."
type: reference
---

`docmd` es un compilador de documentación en Markdown de código abierto (MIT) que genera HTML estático puro, CSS y ~9 KB de JavaScript puro comprimido con gzip, sin empaquetar React, Vue ni ningún runtime SPA de frontend. En un sitio de 112 páginas, `docmd` v0.11 compila en frío en menos de un segundo y ejecuta recompilaciones incrementales en milisegundos gracias a su caché `.docmd/`. Esta ficha compara `docmd` con Docusaurus, VitePress, MkDocs Material, Astro Starlight y Mintlify para ayudarte a elegir la herramienta adecuada para tu repositorio.

## Arquitectura y huella en tiempo de ejecución

A diferencia de las herramientas de documentación hidratadas con React o Vue, `docmd` entrega HTML prerrenderizado con mejora progresiva ligera (transiciones SPA, atajos de teclado y búsqueda con carga diferida).

| Métrica | docmd v0.11 | VitePress | MkDocs Material | Astro Starlight | Docusaurus |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entorno de ejecución** | Node.js 20+ (motores Rust / Python opcionales) | Node.js + Vite + Vue | Python + pip | Node.js + Astro | Node.js + React + Webpack |
| **Inicio sin configuración** | `npx @docmd/core dev` | Requiere scaffolding | Requiere `mkdocs.yml` | Requiere scaffolding | Requiere scaffolding |
| **Estrategia de JS en cliente** | JS puro, búsqueda y Mermaid diferidos | Hidratación SPA de Vue | JS puro | Islas (cero JS por defecto) | Hidratación SPA completa de React |
| **Caché de compilación incremental** | Integrada (`.docmd/`) | Caché de Vite | Plugin | Caché de Astro | Caché de Webpack |

## Matriz de capacidades integradas

| Capacidad | docmd | Docusaurus | VitePress | MkDocs Material | Starlight | Mintlify |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Búsqueda de palabras clave sin conexión** | Integrada | Plugin / Algolia | Integrada | Integrada | Pagefind | Alojada |
| **Búsqueda vectorial semántica sin conexión** | Integrada (opcional) | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | ::: icon x color:danger /::: | Alojada |
| **Salidas para IA (`llms.txt`, OKF, MCP)** | Integradas | Plugins | Plugins | Plugins | Plugins | Parcial |
| **Asistente de IA integrado (BYOK / Cloud)** | Integrado (opcional) | Terceros | Terceros | Terceros | Terceros | Alojado (de pago) |
| **Espacios de trabajo multiproyecto** | Integrados | Plugin | ::: icon x color:danger /::: | Plugin | ::: icon x color:danger /::: | Alojados |
| **Versionado + i18n con respaldo automático** | Integrado | Integrado (404 si falta idioma) | Parcial (404 si falta idioma) | Externo (`mike`) | i18n integrado (sin versionado) | Alojado |
| **Renderizador OpenAPI + consola interactiva** | Integrado | Plugin | Plugin | Plugin | Plugin | Integrado |
| **Blog integrado y feed RSS 2.0** | Integrado | Integrado | Personalizado | Integrado (Insiders) | Plugin | Personalizado |
| **Auditor estático de seguridad y enlaces (`doctor`)** | Integrado (`lite-audit`) | Solo enlaces rotos | Solo enlaces rotos | Modo estricto | Solo enlaces rotos | Alojado |
| **Código abierto autoalojable (MIT)** | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | ::: icon check color:success /::: | Propietario |

## Cuándo elegir docmd

Elige `docmd` cuando busques:

- **Un solo compilador para salidas humanas y de IA**: documentación HTML, búsqueda sin conexión, `llms.txt`, grafos de conceptos OKF, Agent Skills y un servidor MCP local generados desde una única carpeta de Markdown.
- **Cero mantenimiento de frameworks frontend**: sin actualizaciones de React, Vue ni bundlers para mantener tu documentación técnica.
- **Espacios de trabajo multiproyecto con versiones e i18n**: combina varios repositorios o librerías en una sola compilación `site/` con respaldo automático al idioma predeterminado.
- **Control autoalojado con IA BYOK opcional**: despliega HTML estático en cualquier parte y añade Cloud Relay o IA autoalojada sin quedar atado a un plan de alojamiento de pago.

Elige un generador basado en frameworks (como Docusaurus, VitePress o Starlight) si tus páginas de documentación incrustan de forma intensiva componentes complejos y con estado de React, Vue o Svelte directamente desde el código principal de tu producto.

## Relacionado

::: grids
    ::: grid
        ::: tile "Guía de migración" url:"./migration/index.md" icon:"arrow-right-left" description:"Migra desde Docusaurus, MkDocs, VitePress, Starlight y otras 16 herramientas con un solo comando CLI." /:::
    :::
    ::: grid
        ::: tile "Migración desde Docusaurus" url:"./blog/migrating-from-docusaurus.md" icon:"newspaper" description:"Recorrido paso a paso para mover un sitio de Docusaurus en producción a docmd." /:::
    :::
    ::: grid
        ::: tile "Notas de la versión (v0.11.0)" url:"./release-notes/0-11-0.md" icon:"package-check" description:"Consulta las mejoras medidas en velocidad de compilación y tamaño de carga en la v0.11." /:::
    :::
:::
