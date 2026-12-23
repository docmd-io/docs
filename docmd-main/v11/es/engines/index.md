---
title: "Motores de ejecución"
description: "Compara los tres motores de ejecución aislados de docmd (JavaScript, Rust y Python), configura la selección de motor y conoce el respaldo automático."
type: engine
---

`docmd` separa la orquestación de Markdown de las operaciones intensivas de E/S, consultas de historial Git y cálculo vectorial de búsqueda detrás de un contrato de **motor de ejecución** aislado. Elige entre tres motores oficiales (`js`, `rust` y `python`) sin modificar tus archivos Markdown ni tus complementos.

![Ilustración de la arquitectura de motores de ejecución](/assets/images/docs/engines-architecture.webp){.size-large .align-centre}

## Motores disponibles

| Motor | Valor de configuración | Paquete | Requisito de ejecución | Ideal para |
| :--- | :--- | :--- | :--- | :--- |
| **[JavaScript](./js.md)** *(por defecto)* | `"js"` | `@docmd/engine-js` | Node.js 20+ (integrado) | Cualquier proyecto por defecto; sin binarios nativos ni dependencias extra |
| **[Rust](./rust.md)** | `"rust"` | `@docmd/engine-rust` | Binario precompilado NAPI-RS por plataforma | Grandes monorepos, E/S de archivos en paralelo y cálculo vectorial semántico |
| **[Python](./python.md)** | `"python"` | `@docmd/engine-python` | Python 3.8+ | Equipos centrados en Python y entornos CI estandarizados en herramientas Python |

## Activar un motor

Define la propiedad `engine` en el nivel superior de `docmd.config.json` (por defecto es `"js"` si se omite):

```json "docmd.config.json"
{
  "engine": "rust"
}
```

Cuando configuras `"rust"` o `"python"`, `docmd` instala el paquete del motor bajo demanda si no está presente y recurre de forma transparente a `"js"` siempre que falte el binario nativo o el intérprete de Python en la máquina anfitriona.

## Contrato compartido de tareas aisladas

Los tres motores implementan exactamente el mismo conjunto autorizado de 12 tareas de worker:

- **Sistema de archivos**: `file:discover`, `file:read`, `file:readBatch`, `file:write`, `file:exists`
- **Metadatos Git**: `git:log`, `git:status`
- **Búsqueda y vectores**: `search:index`, `search:chunk`, `search:chunkBatch`, `search:quantize`, `search:cosine`

Como cada motor respeta la misma frontera tipada de tareas, cambiar de motor nunca altera el HTML generado, las URL ni el comportamiento de los complementos.

## Diagnóstico de motores

Ejecuta `docmd doctor` para comprobar que el binario del motor o el intérprete de Python configurado se resuelve correctamente y supera las verificaciones de estado antes de desplegar.

## Explorar motores

::: grids
    ::: grid
        ::: tile "Motor JavaScript" url:"./js.md" icon:"cpu" badge:"Por defecto" description:"Motor Node.js sin dependencias integrado en todas las instalaciones de docmd." /:::
    :::
    ::: grid
        ::: tile "Motor Rust" url:"./rust.md" icon:"zap" description:"Acelerador nativo NAPI-RS con binarios por plataforma sin scripts postinstall." /:::
    :::
    ::: grid
        ::: tile "Motor Python" url:"./python.md" icon:"terminal" description:"Worker persistente JSON-RPC por stdio en Python 3.8+ con apagado automático por inactividad." /:::
    :::
:::
