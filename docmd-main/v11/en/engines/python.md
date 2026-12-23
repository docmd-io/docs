---
title: "Python Engine"
description: "Run docmd worker tasks through a persistent Python 3.8+ JSON-RPC worker using @docmd/engine-python."
type: engine
---

`@docmd/engine-python` executes `docmd`'s sandboxed worker tasks through a persistent Python 3 (`>= 3.8`) stdio JSON-RPC worker (`python/runner.py --listen`). It stays warm across batched build operations, shuts down automatically after 30s of idle time, and falls back to `@docmd/engine-js` if Python 3.8+ is not installed.

## Enable the engine

Set `"engine": "python"` in `docmd.config.json`:

```json "docmd.config.json"
{
  "engine": "python"
}
```

## Supported platforms and runtime

- **Requirement**: Python 3.8 or newer on macOS, Linux, or Windows.
- **Interpreter discovery order**:
  1. `DOCMD_PYTHON` environment variable (explicit binary path, useful inside virtual environments or Conda)
  2. `python3` on `PATH`
  3. `python` on `PATH`
- **Automatic fallback**: If no compatible Python 3.8+ interpreter is found, `docmd` falls back seamlessly to `@docmd/engine-js`.

```bash
DOCMD_PYTHON=/opt/venv/bin/python3 npx @docmd/core build
```

## Capabilities and trade-offs

- **Persistent JSON-RPC worker**: Avoids cold-spawning Python per file by keeping a single stdio worker alive during the build, with a one-shot fallback if the persistent stream closes.
- **Full task parity**: Supports the same 12 allowlisted tasks (`file:*`, `git:*`, `search:*`) as the JavaScript and Rust engines.
- **Trade-off**: Stdio JSON serialisation adds higher IPC overhead than in-process `"js"` or native `"rust"` on high-frequency small calls. Best suited for Python-native CI environments or teams extending `docmd` alongside Python toolchains.

## Plugin and API integration

Plugins dispatch tasks transparently via `ctx.runWorkerTask(...)`. Run `docmd doctor` to confirm that `DOCMD_PYTHON` / `python3` is detected and meets the `>= 3.8` version floor.

## Related

::: grids
    ::: grid
        ::: tile "Engines Overview" url:"./index.md" icon:"cpu" description:"Compare JavaScript, Rust, and Python execution engines." /:::
    :::
    ::: grid
        ::: tile "JavaScript Engine" url:"./js.md" icon:"cpu" description:"Default zero-dependency Node.js engine." /:::
    :::
:::
