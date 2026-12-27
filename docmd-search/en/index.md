---
title: "docmd-search"
description: "Offline hybrid BM25 and semantic vector search engine for documentation. Local ONNX embeddings, zero-network model caching, and a sub-3KB browser client."
---

`docmd-search` is an offline hybrid BM25 and semantic vector search engine for documentation and static sites. Vector embeddings are generated locally at build time using ONNX Runtime and Int8 quantisation, while the browser client runs sub-millisecond keyword and cosine similarity ranking with zero external API calls, zero telemetry, and no client-side neural network weights.

::: callout tip "Zero-Config CLI"
Run `npx docmd-search ./docs` against any Markdown, HTML, or text folder. It works out of the box with no cloud accounts, API keys, or manual config files.
:::

## Ways to Use It

`docmd-search` works both as a standalone command-line tool and as the semantic search plugin for [docmd](https://docmd.io) documentation sites.

::: grids
    ::: grid
        ::: tile "Standalone CLI" url:"./cli.md" icon:"terminal" badge:"CLI" cta:"Explore CLI"
        Run `npx docmd-search ./docs` to index any folder and search interactively from your terminal, or pass `--ui` for a local browser preview.
        :::
    :::
    ::: grid
        ::: tile "docmd Plugin" url:"./configuration.md#docmd-integration" icon:"puzzle" badge:"Plugin" cta:"Configure plugin"
        Set `"semantic": true` inside `docmd.config.json` to compile offline vector indexes automatically during every site build.
        :::
    :::
:::

## Overview

```
Build time (Node.js)                    Search time (Browser, <3KB)
───────────────────                     ──────────────────────────
 Crawl markdown files (parallel)         Load manifest.json
   → Heading-aware chunking                → Load batches/000.json (search ready)
     → Local-first ONNX embedding            → Stream remaining batches in background
       → Float32 → Int8 quantisation           → Zero-alloc BM25 + cosine scoring
         → Ternary / PQ compression              → Display ranked search results
           → Atomic index write (_docmd-search/)
```

At build time, `docmd-search` computes vector embeddings locally on your machine or CI runner using cached `q8` ONNX weights. In the browser, the runtime loads pre-computed integer vectors and combines BM25 keyword saturation with cosine similarity locally.

## Curated Models and BYOM

`docmd-search` (`v0.2.1`) ships two curated Int8-quantised (`q8`) ONNX defaults and accepts any custom Hugging Face ONNX repository or local model directory:

| Option | Model ID | Size (`q8`) | Dimensions | Best For |
| :--- | :--- | :---: | :---: | :--- |
| **English (Default)** | `Snowflake/snowflake-arctic-embed-xs` | `~22 MB` | 384d | Fast English technical documentation |
| **Multilingual + Code** | `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | Multilingual docs (200+ languages, 52 enhanced + code, 32k context) |
| **Bring Your Own (BYOM)** | Any Hugging Face ONNX repo ID or local path | Custom | Auto-detected | Regional or domain-specific models (`--model` or `plugins.search.model`) |

Legacy `Xenova/*` models (`Xenova/all-MiniLM-L6-v2`, `Xenova/paraphrase-multilingual-MiniLM-L12-v2`, `Xenova/multilingual-e5-small`, `Xenova/paraphrase-multilingual-mpnet-base-v2`) remain supported for backwards compatibility.

## Key Features

::: grids
    ::: grid
        ::: tile "Zero-Network Local Cache" icon:"wifi-off" badge:"Offline"
        Cached ONNX weights in `~/.docmd-search/models/` load directly with `local_files_only: true`, enabling air-gapped builds and fast CI cache hits with zero Hugging Face network calls.
        :::
    :::
    ::: grid
        ::: tile "Progressive Batch Loading" icon:"zap" badge:"Fast"
        Search becomes interactive as soon as batch `000` loads. Incremental builds combine Git status (`-z`) and `mtime` checks so unchanged files are skipped.
        :::
    :::
    ::: grid
        ::: tile "Sub-3KB Browser Client" icon:"package" badge:"Lightweight"
        The browser runtime is under **3 KB gzipped** with a zero-allocation keyword and integer cosine hot loop. No WASM runtimes or model weights are shipped to readers.
        :::
    :::
    ::: grid
        ::: tile "Resumable Atomic Builds" icon:"refresh-cw" badge:"Reliable"
        Manifest updates write atomically and interrupted indexing runs resume from the last completed batch while keeping partial indexes searchable.
        :::
    :::
:::

## Quick Start

::: tabs
::: tab "Standalone CLI" icon:terminal
```bash
# Index any folder and launch interactive terminal search
npx docmd-search ./docs

# Index with the built-in multilingual + code model
npx docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX

# Bring your own Hugging Face ONNX model
npx docmd-search ./docs --model Xenova/bge-small-zh-v1.5

# Index and launch a local browser preview
npx docmd-search ./docs --ui
```
::: /tab

::: tab "docmd Plugin" icon:puzzle
```bash
npm install docmd-search
```

Enable semantic search in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "Snowflake/snowflake-arctic-embed-xs"
    }
  }
}
```
::: /tab
::: /tabs

On your first CLI run, an interactive wizard prompts you to choose between the English default, the Multilingual + Code model, or a custom BYOM model ID. Documents are crawled, split by heading, embedded locally, and written to `_docmd-search/`.

## Documentation Pages

::: grids
    ::: grid
        ::: tile "Getting Started" url:"./getting-started.md" icon:"rocket" cta:"Start here"
        Install `docmd-search`, select a curated or custom model, and generate your first index.
        :::
    :::
    ::: grid
        ::: tile "Configuration" url:"./configuration.md" icon:"settings" cta:"View options"
        Four-tier config precedence, BYOM models, CI caching, and `docmd.config.json` setup.
        :::
    :::
    ::: grid
        ::: tile "How It Works" url:"./how-it-works.md" icon:"cpu" cta:"Read architecture"
        Capability-first engine routing, chunking, Int8 quantisation, and hybrid scoring.
        :::
    :::
    ::: grid
        ::: tile "CLI, API & Browser Client" url:"./api.md" icon:"braces" cta:"Inspect API"
        Reference guides for the [CLI](cli), [Programmatic Node.js API](api), and [Browser Client](browser-client).
        :::
    :::
:::

## Architecture

`docmd-search` and `docmd` are independent packages built to compose cleanly:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        docmd-search (standalone)                    │
│                                                                     │
│  CLI → Index directory → _docmd-search/ batches → Terminal search   │
│                              │                                      │
│                              │ --ui flag                            │
│                              ▼                                      │
│                    Start docmd preview server                       │
│                    (docmd serves the web UI)                        │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                        docmd (documentation engine)                 │
│                                                                     │
│  docmd.config.json → Build site → @docmd/plugin-search              │
│                              │                                      │
│                              │ semantic: true                       │
│                              ▼                                      │
│                    Run docmd-search indexer                         │
│                    (Generates _docmd-search/ asset bundle)          │
└─────────────────────────────────────────────────────────────────────┘
```
