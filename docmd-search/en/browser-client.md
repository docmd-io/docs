---
title: "Browser Client"
description: "Integrate docmd-search/client into any web page. Under 3KB gzipped, zero neural network weights, progressive batch loading, and zero-allocation hybrid scoring."
---

The `docmd-search/client` browser runtime (under 3 KB gzipped) loads pre-built static index batches and evaluates hybrid BM25 keyword and Int8 cosine similarity queries directly in the browser without Web Workers, WASM modules, or client-side neural network weights.

## Installation and Import

::: tabs
::: tab "npm Package" icon:package
```bash
npm install docmd-search
```

```javascript
import { load, search, isReady, getProgress, getChunkCount } from 'docmd-search/client';
```
::: /tab

::: tab "CDN Bundle" icon:globe
```html
<script src="https://unpkg.com/docmd-search/dist/client/index.js"></script>
<script>
  const { load, search, isReady } = window.DocmdSearch;
</script>
```
::: /tab
::: /tabs

## Basic Usage

```javascript
import { load, search } from 'docmd-search/client';

// Load pre-built index from _docmd-search/
await load('/_docmd-search');

// Run a hybrid query
const results = search('deploy kubernetes', 10);

for (const result of results) {
  console.log(`${result.chunk.file} → ${result.chunk.heading} (${result.score.toFixed(2)})`);
}
```

## Client API Reference

### `load(basePath, onBatchLoaded?)`

Fetches `manifest.json` from `basePath`, loads `batches/000.json` and `batches/000.bin` in parallel so search becomes ready immediately, and streams any remaining batches asynchronously during browser idle time (`requestIdleCallback`).

```typescript
function load(
  basePath: string,
  onBatchLoaded?: (loaded: number, total: number) => void
): Promise<void>
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `basePath` | `string` | Relative or absolute URL directory containing `manifest.json` and `batches/` |
| `onBatchLoaded` | `(loaded: number, total: number) => void` | Optional callback invoked after each batch loads |

```javascript
await load('/_docmd-search', (loaded, total) => {
  const percent = Math.round((loaded / total) * 100);
  console.log(`Index loading progress: ${percent}% (${loaded}/${total} batches)`);
});
```

::: callout info "Instant Batch 0 Availability"
Search works as soon as batch `000` finishes loading. Remaining batches merge into memory in the background without blocking user input.
:::

### `search(query, topK?)`

Scores loaded chunks with a zero-allocation keyword loop followed by Int8 cosine similarity reranking.

```typescript
function search(query: string, topK?: number): SearchResult[]
```

| Parameter | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `query` | `string` | *(required)* | Search query string |
| `topK` | `number` | `10` | Maximum results returned |

**Return value:** `SearchResult[]`

```typescript
interface SearchResult {
  score: number;              // Normalised relevance score (0.0 to 1.0)
  chunk: {
    file: string;             // Relative source document path
    heading?: string;         // Heading section context
    text: string;             // Chunk text snippet
    range: [number, number];  // Byte offset range in original source
  };
}
```

::: callout warning "Call load() First"
Calling `search()` before `load()` finishes loading batch `000` throws an error. Guard interactive inputs with `isReady()`.
:::

### `isReady()`

Returns `true` once at least the first batch has loaded.

```typescript
function isReady(): boolean
```

### `getProgress()`

Returns the count of loaded and total batches.

```typescript
function getProgress(): { loaded: number; total: number }
```

### `getChunkCount()`

Returns the total number of chunks currently loaded into memory.

```typescript
function getChunkCount(): number
```

### `cosineSimilarity(a, b)`

Computes cosine similarity between two `Int8Array` vectors.

```typescript
function cosineSimilarity(a: Int8Array, b: Int8Array): number
```

## Standalone HTML Integration Example

```html
<input type="text" id="search-input" placeholder="Loading search index..." disabled />
<div id="search-results"></div>

<script type="module">
  import { load, search, isReady } from 'docmd-search/client';

  const input = document.getElementById('search-input');
  const resultsEl = document.getElementById('search-results');

  await load('/_docmd-search', (loaded, total) => {
    input.placeholder = `Loading index... ${Math.round((loaded / total) * 100)}%`;
  });

  input.placeholder = 'Search documentation...';
  input.disabled = false;
  input.focus();

  let timer;
  input.addEventListener('input', () => {
    clearTimeout(timer);
    timer = setTimeout(() => {
      if (!isReady()) return;
      const results = search(input.value, 8);
      resultsEl.innerHTML = results
        .map((r) => `
          <a href="/${r.chunk.file.replace(/\.md$/, '/')}">
            <strong>${r.chunk.heading || r.chunk.file}</strong>
            <p>${r.chunk.text.slice(0, 120)}...</p>
          </a>
        `)
        .join('');
    }, 150);
  });
</script>
```

## Hybrid Scoring Algorithm

Queries execute in two fast arithmetic stages over pre-lowercased chunks:

1. **Zero-allocation BM25 term matching**: Counts each query term using `indexOf` loops (avoiding intermediate string splits) with saturation dampening:

$$\text{keywordScore} = \sum \frac{\text{count}(t)}{\text{count}(t) + 1.5}$$

2. **Int8 vector cosine reranking**: Uses the top keyword match vector as the reference vector, computes cosine similarity against candidate chunks, and blends scores into $[0, 1]$:

$$\text{normalisedKw} = \frac{\text{keywordScore}}{\text{keywordScore} + 1}$$

$$\text{finalScore} = (\text{normalisedKw} \times 0.6) + (\text{cosineSimilarity} \times 0.4)$$

## Legacy Single-File Compatibility

If `manifest.json` is not found at `basePath`, `load()` automatically falls back to reading legacy single-file `search-index.json` and `search-index.bin` bundles.
