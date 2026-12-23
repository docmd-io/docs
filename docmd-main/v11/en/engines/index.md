---
title: "Execution Engines"
description: "Compare docmd's three sandboxed execution engines (JavaScript, Rust, and Python), configure engine selection, and understand automatic fallback."
type: engine
---

`docmd` separates Markdown orchestration from heavy I/O, Git history queries, and vector search maths behind a sandboxed **Execution Engine** contract. Choose between three official engines (`js`, `rust`, and `python`) with zero changes to your Markdown files or plugins.

![Execution engines architecture illustration](/assets/images/docs/engines-architecture.webp){.size-large .align-centre}

## Available engines

| Engine | Config value | Package | Runtime requirement | Best for |
| :--- | :--- | :--- | :--- | :--- |
| **[JavaScript](./js.md)** *(default)* | `"js"` | `@docmd/engine-js` | Node.js 20+ (built-in) | Every project by default; zero native binaries or extra dependencies |
| **[Rust](./rust.md)** | `"rust"` | `@docmd/engine-rust` | Prebuilt NAPI-RS platform binary | Large monorepo workspaces, fast parallel file I/O, and semantic vector maths |
| **[Python](./python.md)** | `"python"` | `@docmd/engine-python` | Python 3.8+ | Python-centric teams and CI runners standardising on Python tooling |

## Enable an engine

Set top-level `engine` in `docmd.config.json` (defaults to `"js"` when omitted):

```json "docmd.config.json"
{
  "engine": "rust"
}
```

When you configure `"rust"` or `"python"`, `docmd` installs the engine package on demand if missing and transparently falls back to `"js"` whenever a native binary or Python runtime is unavailable on the host machine.

## Shared sandboxed task contract

All three engines implement the exact same allowlisted set of 12 worker tasks:

- **Filesystem**: `file:discover`, `file:read`, `file:readBatch`, `file:write`, `file:exists`
- **Git metadata**: `git:log`, `git:status`
- **Search and vectors**: `search:index`, `search:chunk`, `search:chunkBatch`, `search:quantize`, `search:cosine`

Because every engine obeys the same typed task boundary, switching engines never alters generated HTML, URLs, or plugin behaviour.

## Engine diagnostics

Run `docmd doctor` to verify that your configured engine binary or Python interpreter resolves cleanly and passes health checks before deploying.

## Explore engines

::: grids
    ::: grid
        ::: tile "JavaScript Engine" url:"./js.md" icon:"cpu" badge:"Default" description:"Zero-dependency Node.js engine built into every docmd install." /:::
    :::
    ::: grid
        ::: tile "Rust Engine" url:"./rust.md" icon:"zap" description:"Native NAPI-RS accelerator with zero-postinstall per-platform binaries." /:::
    :::
    ::: grid
        ::: tile "Python Engine" url:"./python.md" icon:"terminal" description:"Persistent Python 3.8+ stdio JSON-RPC worker with idle auto-shutdown." /:::
    :::
:::
