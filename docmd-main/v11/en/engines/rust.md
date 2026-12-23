---
title: "Rust Engine"
description: "Accelerate large docmd workspaces and semantic vector workloads with @docmd/engine-rust and prebuilt per-platform NAPI-RS binaries."
type: engine
---

`@docmd/engine-rust` is a native NAPI-RS execution engine compiled in Rust for multi-threaded file discovery, batch disk reads, Git metadata collection, and Int8 semantic vector quantisation. It ships prebuilt per-platform npm packages via `optionalDependencies` with zero `postinstall` scripts and zero Rust toolchain required on your machine.

## Enable the engine

Set `"engine": "rust"` in `docmd.config.json` (or install `@docmd/engine-rust` directly):

```json "docmd.config.json"
{
  "engine": "rust"
}
```

When `"engine": "rust"` is set, `docmd` auto-installs `@docmd/engine-rust` on demand if it is not already in your project dependencies.

## Supported platforms and per-platform binaries

npm, pnpm, yarn, and Bun download only the single native binary matching your OS and CPU architecture via `optionalDependencies`:

| Platform package | Target | Binary |
| :--- | :--- | :--- |
| `@docmd/engine-rust-darwin-arm64` | macOS Apple Silicon | `docmd-engine-darwin-arm64.node` |
| `@docmd/engine-rust-darwin-x64` | macOS Intel | `docmd-engine-darwin-x64.node` |
| `@docmd/engine-rust-linux-x64` | Linux x64 (glibc) | `docmd-engine-linux-x64.node` |
| `@docmd/engine-rust-linux-arm64` | Linux ARM64 (glibc) | `docmd-engine-linux-arm64.node` |
| `@docmd/engine-rust-win32-x64` | Windows x64 | `docmd-engine-win32-x64.node` |

On unsupported targets (such as Linux musl or 32-bit hosts), `@docmd/engine-rust` degrades gracefully to `@docmd/engine-js` with zero build failure.

## Capabilities and trade-offs

- **Where it shines**: Large multi-project workspaces (500+ Markdown pages), batch file reads (`file:readBatch`), recursive glob discovery (`file:discover`), and Int8 vector quantisation/cosine similarity (`search:quantize`, `search:cosine`).
- **Batching matters**: Crossing the Node-to-Rust NAPI boundary carries a small per-call serialisation cost. `docmd` batches work (`file:readBatch`, `search:chunkBatch`) so native throughput outweighs boundary overhead; on tiny sites (< 50 pages), `"js"` and `"rust"` perform nearly identically.
- **No `postinstall` scripts**: Safe under `pnpm` strict builds and `--ignore-scripts` CI environments.

## Plugin and API integration

Custom plugins invoke Rust-accelerated tasks automatically whenever they call `ctx.runWorkerTask(...)`. Verify active native binary resolution anytime with `docmd doctor`.

## Related

::: grids
    ::: grid
        ::: tile "Engines Overview" url:"./index.md" icon:"cpu" description:"Compare all three execution engines and shared worker tasks." /:::
    :::
    ::: grid
        ::: tile "Python Engine" url:"./python.md" icon:"terminal" description:"Run the persistent Python 3.8+ worker engine." /:::
    :::
:::
