---
title: "JavaScript Engine"
description: "Reference for @docmd/engine-js, docmd's default zero-dependency Node.js execution engine."
type: engine
---

`@docmd/engine-js` is the default execution engine bundled with `@docmd/core`. Built entirely on standard Node.js built-ins (`fs/promises` and `child_process.execFile`), it requires zero native compilation, zero extra runtimes, and works identically across every platform running Node.js 20 or newer.

## Enable the engine

The JavaScript engine is active by default. To declare it explicitly in `docmd.config.json`:

```json "docmd.config.json"
{
  "engine": "js"
}
```

## Supported platforms and runtime

- **Runtime**: Node.js 20+ (macOS, Linux, Windows, Docker, CI runners, ARM64, x64, musl, glibc).
- **Zero native binaries**: Never blocked by corporate registries, Alpine Linux musl images, or locked-down sandbox containers.
- **Universal fallback**: Even when `"rust"` or `"python"` is configured, `@docmd/engine-js` serves as the automatic fallback if a host lacks the target native binary or interpreter.

## Capabilities and trade-offs

- **Complete task coverage**: Implements all 12 sandboxed tasks (`file:*`, `git:*`, `search:*`) with deterministic incremental caching via `.docmd/`.
- **Zero serialisation overhead**: Runs in-process inside the Node.js event loop, avoiding cross-process marshalling costs on small-to-medium documentation sites (under ~500 pages).
- **When to switch**: For multi-thousand-page repositories or heavy semantic vector chunking/quantisation workloads, switching to the [Rust Engine](./rust.md) parallelises file reads and vector arithmetic across native threads.

## Plugin and API integration

Plugins dispatch tasks through `ctx.runWorkerTask(taskType, payload)` rather than calling engine internals directly. See [Plugin SDK](../api/plugins.md) and [Node & Runtime Utilities](../api/node.md) for programmatic `loadEngine()` and `registerEngine()` usage.

## Related

::: grids
    ::: grid
        ::: tile "Engines Overview" url:"./index.md" icon:"cpu" description:"Compare JavaScript, Rust, and Python engines side by side." /:::
    :::
    ::: grid
        ::: tile "Rust Engine" url:"./rust.md" icon:"zap" description:"Accelerate large workspaces with native NAPI-RS binaries." /:::
    :::
:::
