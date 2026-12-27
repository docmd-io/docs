---
title: "Getting Started"
description: "Install docmd-search, choose a curated or custom ONNX embedding model, and index a documentation directory offline."
---

Install `docmd-search`, choose an Int8-quantised embedding model, and build an offline hybrid search index for your documentation in under a minute with no external API keys or cloud services.

## System Requirements

::: callout info "Prerequisites"
- **Node.js 20.0.0+**
- ~50 MB of disk space for the default English model (`Snowflake/snowflake-arctic-embed-xs`, `~22 MB` download) or ~150 MB for the multilingual model (`~93 MB` download)
- Works on macOS, Linux, and Windows
:::

## Installation

::: tabs
::: tab "Project Dependency" icon:package
```bash
npm install -D docmd-search @huggingface/transformers onnxruntime-node
```

Add scripts to your `package.json`:

```json "package.json"
{
  "scripts": {
    "search:index": "docmd-search ./docs",
    "search:ui": "docmd-search ./docs --ui"
  }
}
```
::: /tab

::: tab "Global Installation" icon:globe
```bash
npm install -g docmd-search
npm install -g @huggingface/transformers onnxruntime-node
```
::: /tab

::: tab "npx Execution" icon:zap
```bash
npx docmd-search ./docs
```

Ensure `@huggingface/transformers` and `onnxruntime-node` are resolvable in your project or global Node.js environment.
::: /tab
::: /tabs

## First Run

Run `docmd-search` against any directory containing Markdown, HTML, or plain text files:

```bash
docmd-search ./docs
```

### Selecting an Embedding Model

On your first run, the interactive setup wizard lets you choose one of two curated `q8` ONNX models or enter a custom Hugging Face repository ID or local directory path:

| Model | Model ID | Dimensions | Quantised Size | Best For |
| :--- | :--- | :---: | :---: | :--- |
| **Arctic Embed XS (Default)** | `Snowflake/snowflake-arctic-embed-xs` | 384d | `~22 MB` | Fast English technical documentation |
| **Granite 97M Multilingual R2** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | 384d | `~93 MB` | Multilingual docs (200+ languages, 52 enhanced + code, 32k context) |
| **Bring Your Own (BYOM)** | Any Hugging Face ONNX repo ID or local path | Auto-detected | Custom | Regional or domain-specific models (for example `Xenova/bge-small-zh-v1.5`) |

::: callout warning "Multilingual Documentation"
If your site contains non-English documentation (such as German, Spanish, or Chinese), select `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` or a language-specific BYOM model. The default Arctic Embed XS model is optimised for English prose and technical terms.
:::

### Zero-Network Local-First Cache

The selected model downloads once to `~/.docmd-search/models/` and is shared across all local projects. Starting with `v0.2.1`, `docmd-search` checks `~/.docmd-search/models/<model>` on disk before contacting Hugging Face and loads directly with `local_files_only: true`. If a cache directory is missing or incomplete, it falls back seamlessly to downloading the missing files.

Your global preference is persisted in `~/.docmd-search/config.json`.

::: callout tip "Changing Models Later"
Run `docmd-search --settings` to switch your global model, or pass `--model <id>` to override it for a single run. Whenever the active model changes, `docmd-search` automatically re-indexes your files rather than mixing vectors from different models.
:::

## Indexing Steps

Each indexing run executes six stages:

1. **Crawl**: Scans target files (`.md`, `.txt`, `.html`) in bounded parallel batches while respecting exclude patterns.
2. **Chunk**: Splits documents into heading-aware sections (default: 256 tokens per chunk, 32-token overlap).
3. **Embed**: Computes vector embeddings locally using `q8` ONNX Runtime inference (with GPU or worker-thread acceleration when available).
4. **Quantise**: Scales Float32 embeddings to signed Int8 integers (reducing vector memory by 75%).
5. **Compress**: Applies ternary or product quantisation automatically on large corpora.
6. **Save**: Writes multi-batch `.json` and `.bin` index files plus an atomic `manifest.json` to `_docmd-search/`.

```
_docmd-search/
├── manifest.json         # Index metadata, model ID, dimensions, and file records
├── navigation.json       # Navigation tree structure
└── batches/
    ├── 000.json          # First batch chunk metadata
    ├── 000.bin           # First batch quantised vector data
    └── ...
```

::: callout info "Progressive Batch Loading"
Search becomes ready as soon as `batches/000.json` and `batches/000.bin` load. Subsequent batches stream in asynchronously during idle browser cycles.
:::

## Interactive Terminal Search

After indexing completes, `docmd-search` launches an interactive terminal search UI:

```
   ◆ Search: deploy kubernetes

   1. docs/deployment/kubernetes.md → Deploying to Kubernetes    0.94
   2. docs/deployment/docker.md → Container Orchestration        0.71
   3. docs/getting-started/production.md → Production Setup      0.63
```

Press `Ctrl+C` to exit.

## Web Browser Preview

Launch a local browser search interface served via `docmd`:

```bash
docmd-search ./docs --ui
```

Set `DOCMD_NO_OPEN=1` in headless or CI environments to prevent the browser tab from opening automatically.

## Incremental Re-Indexing

On subsequent runs, `docmd-search` computes dirty files using a NUL-delimited Git (`-z`) and filesystem `mtime`/size union against `manifest.json`, skipping unchanged files automatically:

```bash
docmd-search ./docs
```

## Next Steps

::: grids
    ::: grid
        ::: tile "Configuration" url:"./configuration.md" icon:"settings" cta:"Configure options"
        Customise chunk sizes, BYOM models, CI caching, and `docmd.config.json` integration.
        :::
    :::
    ::: grid
        ::: tile "CLI Reference" url:"./cli.md" icon:"terminal" cta:"Inspect flags"
        Full list of CLI flags, model overrides, and exit codes.
        :::
    :::
    ::: grid
        ::: tile "Programmatic API" url:"./api.md" icon:"braces" cta:"Use in Node.js"
        Integrate indexing and manifest I/O directly into build scripts and CI pipelines.
        :::
    :::
:::
