---
title: "How It Works"
description: "Architecture deep dive for docmd-search: capability-first engine routing, local-first ONNX embedding, Int8 quantisation, atomic multi-batch indexes, and zero-allocation browser search."
---

`docmd-search` splits offline semantic search into two phases: a **build-time** Node.js pipeline that produces compact quantised vector batches, and a **search-time** browser client under 3 KB gzipped that scores queries locally using BM25 and cosine similarity.

## Architecture Overview

```
┌───────────────────────────────────────────────────────────────────┐
│                      BUILD TIME (Node.js)                         │
│                                                                   │
│  Parallel Crawl → Chunk → Embed (Local-First ONNX) → Quantise     │
│                     │                                    │        │
│                     └────────────────────────────────────┘        │
│                                      │                            │
│        Capability-First Engine (Rust → Python → JS → built-in)    │
│                                      │                            │
│                                      ▼                            │
│                            _docmd-search/                         │
│                            ├── manifest.json (atomic write)       │
│                            ├── navigation.json                    │
│                            └── batches/ (000.json + 000.bin)      │
└───────────────────────────────────────────────────────────────────┘
                                       │
                                 Deploy / Host
                                       │
┌───────────────────────────────────────────────────────────────────┐
│                    SEARCH TIME (Browser, <3KB)                    │
│                                                                   │
│  Load manifest → Load batches/000.json + 000.bin → Search ready   │
│                → Stream remaining batches via requestIdleCallback │
│                → Zero-alloc BM25 scoring + Int8 cosine reranking  │
│                → Ranked search results                            │
└───────────────────────────────────────────────────────────────────┘
```

## Capability-First Engine Routing

`docmd-search` routes CPU-intensive text chunking and vector quantisation through an engine adapter (`src/engine.ts`) that probes capabilities once and caches the fallback chain:

| Priority | Engine | Selection Condition |
| :---: | :--- | :--- |
| 1 | **Rust Engine** | `@docmd/engine-rust` native binary installed in `node_modules` |
| 2 | **Python Engine** | `@docmd/engine-python` persistent Python 3 worker available |
| 3 | **JS Engine** | `@docmd/engine-js` module available inside a `docmd` workspace |
| 4 | **Built-in Fallback** | Inline TypeScript/JavaScript engine (always available) |

Before dispatching a task, `runTask()` calls `engine.supports(type)` so unsupported tasks skip straight to the next cached fallback without paying an IPC or N-API round-trip.

::: callout info "Runs Standalone"
`docmd-search` does not require `docmd` or native engine packages. When invoked standalone with `npx docmd-search ./docs`, the built-in fallback handles chunking, quantisation, and similarity automatically.
:::

### Delegated Engine Tasks

| Task | Purpose |
| :--- | :--- |
| `search:chunk` | Splits a single document into heading-aware overlapping chunks |
| `search:chunkBatch` | Batches multiple documents into one engine call to minimise IPC overhead |
| `search:quantize` | Scales Float32 embedding arrays to signed Int8 arrays |
| `search:cosine` | Computes batch cosine similarity scores |

## Build-Time Pipeline Details

### 1. Parallel File Discovery and Dirty-File Detection

The crawler walks target directories with bounded concurrency, matching `include` globs and skipping `exclude` patterns (default extensions: `.md`, `.txt`, `.html`).

During incremental runs, `docmd-search` computes the union of:
- Dirty paths reported by NUL-delimited Git status (`-z`), safely handling spaces and non-ASCII filenames.
- Files whose `mtime` or byte size changed relative to `manifest.json`.

Unchanged files reuse existing batches unless the configured `model` has changed, in which case a full re-index runs automatically.

### 2. Heading-Aware Chunking

Documents split along Markdown headings (`#` through `######`):

- Headings start new chunks and are recorded as section metadata.
- Chunk length respects `chunkSize` (default: 256 tokens).
- Adjacent chunks retain `chunkOverlap` tokens (default: 32 tokens) to avoid splitting phrases across boundaries.
- Each chunk stores its relative `file`, optional `heading`, raw `text`, and source byte `range`.

### 3. Local-First ONNX Vector Embedding

Text chunks are embedded locally using `@huggingface/transformers` and `onnxruntime-node` in Int8-quantised (`q8`) mode:

- **Zero-network warm loads**: Before requesting remote files, `createModelManager()` checks `~/.docmd-search/models/<org>/<model>` for `config.json` and `onnx/`. When present, it loads with `local_files_only: true` and makes zero network requests. Partial or corrupt caches fall back automatically to remote download.
- **Model pooling and auto-detected dimensions**: Curated Arctic Embed XS and Granite 97M Multilingual R2 use `cls` pooling; legacy and custom BYOM models default to `mean` pooling and auto-detect output vector dimensionality from the runtime tensor across both sequential and worker-thread execution.
- **Hardware acceleration**: ONNX Runtime automatically enables GPU execution providers (Apple Metal / CUDA / DirectML) when detected and tunes CPU threading to available cores.

### 4. Vector Quantisation and Compression

Each Float32 embedding vector (for example, 384 dimensions × 4 bytes = 1,536 bytes) is quantised per vector to signed 8-bit integers (`Int8`, 384 bytes per chunk), reducing storage by 75%. For larger documentation corpora, `docmd-search` automatically applies ternary or product compression (`getCompressionType()`).

### 5. Atomic Multi-Batch Storage

Chunks and binary vectors are written to `_docmd-search/batches/` and committed via an atomic `manifest.json` write:

```
_docmd-search/
├── manifest.json         # Schema version, model ID, dimensions, batch count, file records
├── navigation.json       # Navigation tree metadata
└── batches/
    ├── 000.json          # Batch 0 chunk text and metadata
    ├── 000.bin           # Batch 0 quantised binary vectors
    └── ...
```

## Search-Time Browser Runtime

The browser client (`docmd-search/client`) weighs under **3 KB gzipped** and ships zero model weights or WASM binaries.

### Progressive Loading

1. **Manifest fetch**: Loads `manifest.json` to inspect `dimensions` and `batchCount`.
2. **Instant batch 0**: Fetches `batches/000.json` and `batches/000.bin` in parallel and marks the index ready immediately.
3. **Background streaming**: Loads remaining batches during browser idle time (`requestIdleCallback`), pre-lowercasing chunk text once on load.

### Zero-Allocation Hybrid Scoring

Search queries run through a two-stage hybrid algorithm without allocating temporary split arrays in the keyword hot loop:

#### Stage 1: BM25 Term Saturation

Each query term is counted via `indexOf` loops over pre-lowercased chunks and dampened with BM25-style saturation:

$$\text{keywordScore} = \sum \frac{\text{count}(t)}{\text{count}(t) + 1.5}$$

#### Stage 2: Int8 Cosine Reranking

The highest-scoring keyword match's Int8 vector serves as the semantic anchor. Cosine similarity is calculated against candidate vectors and blended with the normalised keyword score in $[0, 1]$:

$$\text{normalisedKw} = \frac{\text{keywordScore}}{\text{keywordScore} + 1}$$

$$\text{finalScore} = (\text{normalisedKw} \times 0.6) + (\text{cosineSimilarity} \times 0.4)$$

## Index Schema Reference

### manifest.json

```json "manifest.json"
{
  "version": 3,
  "model": "Snowflake/snowflake-arctic-embed-xs",
  "dimensions": 384,
  "status": "complete",
  "totalChunks": 1247,
  "batchCount": 3,
  "files": {
    "docs/index.md": { "mtime": 1766300000000, "size": 2048 },
    "docs/guide.md": { "mtime": 1766300100000, "size": 4096 }
  }
}
```

### batches/000.json

```json "batches/000.json"
{
  "batchId": 0,
  "dimensions": 384,
  "compression": "none",
  "vectorCount": 500,
  "chunks": [
    {
      "file": "docs/index.md",
      "heading": "Getting Started",
      "text": "Run docmd-search...",
      "range": [0, 256]
    }
  ]
}
```
