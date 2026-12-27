---
title: "Programmatic API"
description: "Node.js TypeScript and JavaScript API reference for docmd-search: indexing pipelines, model profiles, BYOM resolution, index I/O, and exported types."
---

Import `docmd-search` directly in Node.js scripts, build tools, or CI pipelines to generate offline semantic indexes, inspect model profiles, or read and write index batches programmatically. Starting with `v0.1.9`, complete TypeScript declaration files (`.d.ts`) are emitted and ordered first in `package.json` `exports` for strict `NodeNext` resolution.

```bash
npm install docmd-search
```

## Primary Indexing Pipeline

### `indexDirectory(options, onProgress?)`

Crawls, chunks, embeds, quantises, and writes a documentation directory to disk, returning the in-memory `SearchIndex`.

```typescript
import { indexDirectory } from 'docmd-search';

const index = await indexDirectory(
  {
    rootDir: './docs',
    outDir: '_docmd-search',
    model: 'Snowflake/snowflake-arctic-embed-xs',
    include: ['**/*.md'],
    exclude: ['**/drafts/**'],
    chunkSize: 256,
    chunkOverlap: 32,
  },
  (progress) => {
    console.log(`${progress.phase}: ${progress.current}/${progress.total}`);
  }
);

console.log(`Indexed ${index.chunks.length} chunks (${index.dimensions}d)`);
```

**Options:**

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `rootDir` | `string` | Directory to crawl and index |
| `outDir` | `string` | Output directory name relative to `rootDir` (default: `"_docmd-search"`) |
| `model` | `string` | Curated model ID, legacy ID, custom Hugging Face ONNX repo ID, or local path |
| `include` | `string[]` | Glob patterns for files to include |
| `exclude` | `string[]` | Glob patterns for excluded files and folders |
| `chunkSize` | `number` | Maximum tokens per chunk (default: `256`) |
| `chunkOverlap` | `number` | Token overlap between neighbouring chunks (default: `32`) |
| `config` | `SearchConfig` | Full resolved config object |

**Progress Phases:**

| Phase | Description |
| :--- | :--- |
| `crawling` | Discovering files matching `include` / `exclude` rules |
| `chunking` | Splitting files into heading-aware chunks |
| `downloading-model` | Downloading ONNX weights on a cold cache |
| `embedding` | Generating vector embeddings via local ONNX Runtime |
| `saving` | Writing batch files and committing atomic `manifest.json` |
| `complete` | Indexing finished |

## Index Storage and I/O

### Reading Index Files

```typescript
import {
  loadAllBatches,
  loadBatch,
  loadManifest,
  hasSearchableIndex,
} from 'docmd-search';

if (hasSearchableIndex('_docmd-search')) {
  const index = await loadAllBatches('_docmd-search');
  const manifest = await loadManifest('_docmd-search');
  const batch0 = await loadBatch('_docmd-search', 0);
  console.log(manifest?.model, index.chunks.length, batch0?.chunks.length);
}
```

### Manual Index Construction

```typescript
import {
  createSearchIndex,
  saveBatch,
  saveManifest,
  createEmptyManifest,
} from 'docmd-search';

const model = 'Snowflake/snowflake-arctic-embed-xs';
const index = createSearchIndex(chunks, vectors, { model, dimensions: 384 });

const manifest = createEmptyManifest(model, 384);
await saveBatch('_docmd-search', 0, chunks, vectors, 384);
await saveManifest('_docmd-search', manifest);
```

### Vector Quantisation and Compression

```typescript
import {
  quantizeToInt8,
  compressVectors,
  decompressVectors,
  getCompressionType,
} from 'docmd-search';

const int8Vectors = await quantizeToInt8(float32Vectors);
const compression = getCompressionType(chunks.length); // 'none' | 'ternary' | 'pq'
const compressed = compressVectors(int8Vectors, compression);
const restored = decompressVectors(compressed, 384, compression);
```

## Configuration and Model Profiles

### Resolving Configuration Tiers

```typescript
import { resolveConfig, loadGlobalConfig, loadProjectConfig } from 'docmd-search';

// Merges defaults → global (~/.docmd-search) → project (_docmd-search) → overrides
const config = await resolveConfig('./my-project', {
  model: 'onnx-community/granite-embedding-97m-multilingual-r2-ONNX',
  chunkSize: 512,
});

const globalConfig = await loadGlobalConfig();
const projectConfig = await loadProjectConfig('./my-project');
```

### Curated, Legacy, and Custom (BYOM) Model Inspection

```typescript
import {
  AVAILABLE_MODELS,
  LEGACY_MODEL_PROFILES,
  getModelProfile,
  getDefaultModel,
} from 'docmd-search';

// Curated built-in models (Arctic Embed XS + Granite 97M Multilingual R2)
for (const model of AVAILABLE_MODELS) {
  console.log(`${model.id} (${model.dimensions}d, ${model.size}, pooling: ${model.pooling})`);
}

// Resolve curated, legacy, or custom BYOM model IDs
const defaultModel = getDefaultModel();
const multilingual = getModelProfile('onnx-community/granite-embedding-97m-multilingual-r2-ONNX');
const customByom = getModelProfile('Xenova/bge-small-zh-v1.5');
console.log(customByom.custom); // true
console.log(LEGACY_MODEL_PROFILES.length); // 4 backwards-compatible profiles
```

## Model Manager and Local-First Loading

```typescript
import {
  createModelManager,
  checkPeerDeps,
  formatMissingDepsMessage,
} from 'docmd-search';

const missing = checkPeerDeps();
if (missing) {
  console.error(formatMissingDepsMessage(missing.missing));
  process.exit(1);
}

const modelManager = createModelManager(
  'Snowflake/snowflake-arctic-embed-xs',
  (progress) => {
    console.log(`[${progress.phase}] ${progress.message}`);
  }
);

// Loads from ~/.docmd-search/models/ with zero network calls when cached
await modelManager.load();

// Generate Float32 embeddings (auto-detects dimensions for BYOM models)
const vectors = await modelManager.embed(['Offline semantic search', 'Local ONNX embeddings']);
modelManager.dispose();
```

::: callout warning "Peer Dependency Notice"
`createModelManager()` and `indexDirectory()` require `@huggingface/transformers` and `onnxruntime-node`. Index readers (`loadManifest`, `loadAllBatches`) and the browser client work without any ML peer dependencies.
:::

## Engine Adapter Helpers

```typescript
import { getEngine, getActiveEngineId, runTask } from 'docmd-search';

const activeId = await getActiveEngineId(); // 'rust' | 'python' | 'js' | 'builtin'
const { engine } = await getEngine();
const chunks = await runTask('search:chunkBatch', {
  documents: [{ file: 'index.md', text: '# Intro\nHello world' }],
  chunkSize: 256,
  chunkOverlap: 32,
});
```

## Exported Types

```typescript
import type {
  // Core data structures
  SearchIndex,
  SearchResult,
  Chunk,
  VectorEntry,
  IndexOptions,

  // Configuration and models
  SearchConfig,
  ModelProfile,
  GlobalConfig,

  // Index storage and manifests
  IndexManifest,
  BatchMeta,
  NavNode,
  CompressionType,
  FileRecord,

  // Pipeline progress
  IndexDirectoryOptions,
  IndexProgress,
  IndexPhase,
  OnIndexProgress,

  // Model manager and engine adapter
  ModelManager,
  ModelProgress,
  OnModelProgress,
  Engine,
  EngineTask,
  EngineResult,
  LaunchOptions,
} from 'docmd-search';
```
