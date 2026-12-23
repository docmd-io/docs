---
title: "Motor Python"
description: "Ejecuta las tareas de worker de docmd mediante un worker persistente JSON-RPC en Python 3.8+ usando @docmd/engine-python."
type: engine
---

`@docmd/engine-python` ejecuta las tareas aisladas de worker de `docmd` a través de un worker persistente JSON-RPC sobre stdio en Python 3 (`>= 3.8`) (`python/runner.py --listen`). Permanece activo entre operaciones por lotes, se apaga automáticamente tras 30 segundos de inactividad y recurre a `@docmd/engine-js` si Python 3.8+ no está instalado.

## Activar el motor

Configura `"engine": "python"` en `docmd.config.json`:

```json "docmd.config.json"
{
  "engine": "python"
}
```

## Plataformas y entorno compatibles

- **Requisito**: Python 3.8 o superior en macOS, Linux o Windows.
- **Orden de detección del intérprete**:
  1. Variable de entorno `DOCMD_PYTHON` (ruta explícita al binario, útil dentro de entornos virtuales o Conda)
  2. `python3` en `PATH`
  3. `python` en `PATH`
- **Respaldo automático**: Si no se encuentra un intérprete compatible con Python 3.8+, `docmd` recurre sin interrupciones a `@docmd/engine-js`.

```bash
DOCMD_PYTHON=/opt/venv/bin/python3 npx @docmd/core build
```

## Capacidades y consideraciones

- **Worker JSON-RPC persistente**: Evita arrancar Python en frío por cada archivo manteniendo un único worker stdio activo durante la compilación, con respaldo de ejecución única si el flujo persistente se cierra.
- **Paridad total de tareas**: Admite exactamente las mismas 12 tareas autorizadas (`file:*`, `git:*`, `search:*`) que los motores JavaScript y Rust.
- **Consideración**: La serialización JSON por stdio añade mayor sobrecarga de comunicación entre procesos que `"js"` en proceso o `"rust"` nativo en llamadas pequeñas muy frecuentes. Es ideal para entornos CI nativos de Python o equipos que extienden `docmd` junto a cadenas de herramientas en Python.

## Integración con complementos y API

Los complementos despachan tareas de forma transparente mediante `ctx.runWorkerTask(...)`. Ejecuta `docmd doctor` para confirmar que `DOCMD_PYTHON` o `python3` se detectan correctamente y cumplen el mínimo de versión `>= 3.8`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Descripción general de motores" url:"./index.md" icon:"cpu" description:"Compara los motores de ejecución JavaScript, Rust y Python." /:::
    :::
    ::: grid
        ::: tile "Motor JavaScript" url:"./js.md" icon:"cpu" description:"Motor Node.js predeterminado sin dependencias." /:::
    :::
:::
