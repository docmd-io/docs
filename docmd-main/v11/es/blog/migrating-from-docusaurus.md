---
title: "Cómo migrar un sitio de Docusaurus a docmd en menos de 10 minutos"
description: "Recorrido práctico para convertir un repositorio de Docusaurus con docmd migrate --docusaurus, conservando avisos y MDX, y validando enlaces con docmd doctor."
layout: article
date: "2026-12-08"
author:
  name: "Equipo de docmd"
  role: "Ingeniería"
tags: ["Migración", "Docusaurus"]
cover: "/assets/images/blog/migrating-from-docusaurus.webp"
backLabel: "Volver al blog"
---

Docusaurus es un framework de documentación sólido basado en React, pero muchos equipos de ingeniería acaban dedicando más tiempo a actualizar Webpack, React y cientos de megabytes en `node_modules` que a escribir documentación. Migrar un repositorio de Docusaurus centrado en Markdown a `docmd` requiere un único comando CLI y mantiene funcionando tus textos, avisos y etiquetas JSX habituales.

## Paso 1: Previsualiza la migración con simulación

Dentro de tu repositorio actual de Docusaurus, revisa qué va a generar `docmd migrate` sin modificar ningún archivo:

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

Cuando el plan sea correcto, ejecuta la conversión:

```bash
npx @docmd/core migrate --docusaurus
```

`docmd` analiza `docusaurus.config.*` y `sidebars.*` para generar un `docmd.config.json` y un `navigation.json` limpios, mapea tu jerarquía de `docs/` y deja intactos los archivos originales de Docusaurus hasta que verifiques el nuevo sitio.

## Paso 2: Lo que funciona sin reescribir tu Markdown

Dos capas de compatibilidad integradas eliminan casi todo el trabajo manual de buscar y reemplazar:

- **Alias de avisos (admonitions)**: los bloques de Docusaurus (`:::note`, `:::tip`, `:::info`, `:::caution`, `:::danger`) compilan de forma nativa a avisos de `docmd` sin tocar una sola línea.
- **Mapeos MDX integrados (`@docmd/plugin-mdx`)**: los componentes estándar `<Tabs>`, `<Tab>`, `<Callout>`, `<Card>`, `<Cards>` y `<Steps>` compilan en tiempo de construcción mediante `lite-mdx` sin incluir React en el navegador.

En los bloques `<Tabs>` de Docusaurus que solo envuelven fragmentos de código, puedes pasar poco a poco a `::: code-group` para obtener selección sincronizada de pestañas entre páginas con un Markdown más limpio.

## Paso 3: Previsualiza y audita antes del cambio definitivo

Inicia el servidor de vista previa local y ejecuta una compilación estricta junto con la auditoría del espacio de trabajo:

```bash
npx @docmd/core dev
npx @docmd/core build --strict && npx @docmd/core doctor
```

`docmd doctor` señala cualquier importación de React exclusiva de Docusaurus que siga pendiente, enlaces relativos rotos o imágenes estáticas faltantes para que puedas corregirlos en pocos minutos.

## Paso 4: Elimina las dependencias antiguas y despliega

Cuando `docmd doctor` ya no reporte incidencias, elimina `@docusaurus/*`, `react` y `react-dom` de `package.json` (dejando `@docmd/core` en `devDependencies`), genera un flujo de despliegue con `npx @docmd/core deploy --github-pages` (o `--cloudflare`, `--vercel`, `--netlify`) y sube los cambios.

## Lecturas adicionales

- [Guía de migración (las 20 plataformas)](../migration/index.md)
- [Referencia de componentes MDX](../content/mdx.md)
- [Ficha comparativa](../comparison.md)
