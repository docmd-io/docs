---
title: "Motor JavaScript"
description: "Referencia de @docmd/engine-js, el motor de ejecución predeterminado en Node.js sin dependencias de docmd."
type: engine
---

`@docmd/engine-js` es el motor de ejecución predeterminado incluido en `@docmd/core`. Construido por completo sobre módulos nativos de Node.js (`fs/promises` y `child_process.execFile`), no requiere compilación nativa ni entornos adicionales, y funciona de forma idéntica en cualquier plataforma con Node.js 20 o superior.

## Activar el motor

El motor JavaScript está activo por defecto. Para declararlo de forma explícita en `docmd.config.json`:

```json "docmd.config.json"
{
  "engine": "js"
}
```

## Plataformas y entorno compatibles

- **Entorno de ejecución**: Node.js 20+ (macOS, Linux, Windows, Docker, runners CI, ARM64, x64, musl y glibc).
- **Cero binarios nativos**: Nunca se bloquea en registros corporativos, imágenes Alpine Linux musl ni contenedores con restricciones estrictas.
- **Respaldo universal**: Incluso cuando configuras `"rust"` o `"python"`, `@docmd/engine-js` actúa como respaldo automático si el equipo no dispone del binario nativo o intérprete correspondiente.

## Capacidades y consideraciones

- **Cobertura completa de tareas**: Implementa las 12 tareas aisladas (`file:*`, `git:*`, `search:*`) con caché incremental determinista mediante `.docmd/`.
- **Sin sobrecarga de serialización**: Se ejecuta en proceso dentro del bucle de eventos de Node.js, evitando costes de serialización entre procesos en sitios de documentación pequeños y medianos (por debajo de unas 500 páginas).
- **Cuándo cambiar**: En repositorios de varios miles de páginas o cargas intensivas de fragmentación y cuantización vectorial semántica, cambiar al [Motor Rust](./rust.md) paraleliza las lecturas de archivos y el cálculo vectorial en hilos nativos.

## Integración con complementos y API

Los complementos despachan tareas mediante `ctx.runWorkerTask(taskType, payload)` en lugar de invocar directamente elementos internos del motor. Consulta el [SDK de complementos](../api/plugins.md) y [Utilidades de Node y tiempo de ejecución](../api/node.md) para el uso programático de `loadEngine()` y `registerEngine()`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Descripción general de motores" url:"./index.md" icon:"cpu" description:"Compara los motores JavaScript, Rust y Python en paralelo." /:::
    :::
    ::: grid
        ::: tile "Motor Rust" url:"./rust.md" icon:"zap" description:"Acelera espacios de trabajo grandes con binarios nativos NAPI-RS." /:::
    :::
:::
