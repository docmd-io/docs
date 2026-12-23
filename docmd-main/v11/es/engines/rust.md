---
title: "Motor Rust"
description: "Acelera grandes espacios de trabajo de docmd y cargas vectoriales semánticas con @docmd/engine-rust y binarios precompilados NAPI-RS por plataforma."
type: engine
---

`@docmd/engine-rust` es un motor de ejecución nativo NAPI-RS compilado en Rust para descubrimiento multihilo de archivos, lecturas de disco por lotes, recopilación de metadatos Git y cuantización vectorial semántica Int8. Se distribuye en paquetes npm precompilados por plataforma mediante `optionalDependencies`, sin scripts `postinstall` y sin necesidad de tener instalado Rust en tu equipo.

## Activar el motor

Configura `"engine": "rust"` en `docmd.config.json` (o instala `@docmd/engine-rust` directamente):

```json "docmd.config.json"
{
  "engine": "rust"
}
```

Cuando se configura `"engine": "rust"`, `docmd` instala `@docmd/engine-rust` automáticamente bajo demanda si aún no figura entre las dependencias de tu proyecto.

## Plataformas compatibles y binarios por plataforma

npm, pnpm, yarn y Bun descargan únicamente el binario nativo correspondiente a tu sistema operativo y arquitectura de CPU mediante `optionalDependencies`:

| Paquete de plataforma | Destino | Binario |
| :--- | :--- | :--- |
| `@docmd/engine-rust-darwin-arm64` | macOS Apple Silicon | `docmd-engine-darwin-arm64.node` |
| `@docmd/engine-rust-darwin-x64` | macOS Intel | `docmd-engine-darwin-x64.node` |
| `@docmd/engine-rust-linux-x64` | Linux x64 (glibc) | `docmd-engine-linux-x64.node` |
| `@docmd/engine-rust-linux-arm64` | Linux ARM64 (glibc) | `docmd-engine-linux-arm64.node` |
| `@docmd/engine-rust-win32-x64` | Windows x64 | `docmd-engine-win32-x64.node` |

En destinos no compatibles (como Linux musl o sistemas de 32 bits), `@docmd/engine-rust` recurre automáticamente a `@docmd/engine-js` sin fallos de compilación.

## Capacidades y consideraciones

- **Dónde destaca**: Espacios de trabajo multiproyecto grandes (más de 500 páginas Markdown), lecturas de archivos por lotes (`file:readBatch`), descubrimiento recursivo por glob (`file:discover`) y cuantización Int8 / similitud coseno (`search:quantize`, `search:cosine`).
- **Importancia del procesamiento por lotes**: Cruzar la frontera NAPI entre Node y Rust conlleva un pequeño coste de serialización por llamada. `docmd` agrupa el trabajo (`file:readBatch`, `search:chunkBatch`) para que el rendimiento nativo supere ampliamente esa sobrecarga; en sitios muy pequeños (menos de 50 páginas), `"js"` y `"rust"` rinden casi igual.
- **Sin scripts `postinstall`**: Seguro en compilaciones estrictas de `pnpm` y entornos CI con `--ignore-scripts`.

## Integración con complementos y API

Los complementos personalizados invocan automáticamente tareas aceleradas por Rust cada vez que llaman a `ctx.runWorkerTask(...)`. Verifica en cualquier momento la resolución del binario nativo activo con `docmd doctor`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Descripción general de motores" url:"./index.md" icon:"cpu" description:"Compara los tres motores de ejecución y las tareas de worker compartidas." /:::
    :::
    ::: grid
        ::: tile "Motor Python" url:"./python.md" icon:"terminal" description:"Ejecuta el motor con worker persistente en Python 3.8+." /:::
    :::
:::
