---
title: "Contribución y configuración local"
description: "Configura el entorno local para docmd y el espacio de trabajo docs.docmd.io, ejecuta controles de calidad y sincroniza traducciones."
type: guide
---

Configura un clon local de `docmd` o `docmd-io/docs` para contribuir con funcionalidades del framework, plantillas, plugins o mejoras en la documentación.

## Requisitos previos

- **Node.js**: v20 o superior (se recomienda v22 LTS)
- **pnpm**: v10 o superior

## Desarrollo del sitio de documentación

```bash
git clone https://github.com/docmd-io/docs.git
cd docs
pnpm install
npx @docmd/core dev
```

Tu espacio de trabajo local se abre en `http://127.0.0.1:3000`. Pasa `--no-open` (o define `DOCMD_NO_OPEN=true`) en entornos sin interfaz gráfica o remotos.

## Desarrollo del monorepo de docmd

```bash
git clone https://github.com/docmd-io/docmd.git
cd docmd
pnpm install
pnpm build
pnpm prep
```

`pnpm prep` ejecuta todos los controles de publicación: ESLint (cero advertencias), comprobaciones estáticas de seguridad con `lite-audit`, verificación de CVE, todas las suites de pruebas unitarias y de integración, y validación del tarball de consumidor.

## Flujo de verificación y traducciones

1. Actualiza los archivos fuente canónicos en inglés dentro de `docmd-main/v11/en/` usando redacción en inglés británico.
2. Ejecuta `npx @docmd/core build && npx @docmd/core doctor` para confirmar que no haya enlaces rotos ni problemas de auditoría.
3. Replica los cambios de estructura y contenido en `de/`, `es/` y `zh/`, manteniendo intactas las claves de frontmatter, los marcadores de contenedores y los títulos de bloques de código.

## Relacionado

::: grids
    ::: grid
        ::: tile "Guía de contribución en GitHub" url:"external:https://github.com/docmd-io/docmd?tab=contributing-ov-file" icon:"github" description:"Consulta las pautas de PR, convenciones de commits y procedimientos de publicación." /:::
    :::
    ::: grid
        ::: tile "SDK de plugins" url:"./plugins.md" icon:"puzzle" description:"Crea y prueba plugins personalizados de docmd en local." /:::
    :::
:::
