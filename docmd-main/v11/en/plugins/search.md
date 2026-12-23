---
title: "Search Plugin"
description: "Offline MiniSearch keyword search by default plus opt-in Int8 local vector semantic search powered by docmd-search."
type: plugin
---

::: tag "Built-in" color:"success" /::: `@docmd/plugin-search` compiles a compressed offline keyword index (`search-index.json`) using [MiniSearch](https://github.com/lucaong/minisearch) with zero backend infrastructure, and supports opt-in offline Int8 vector semantic search powered by [`docmd-search`](/search/).

![Offline keyword and vector semantic search illustration](/assets/images/blog/semantic-search.webp){.size-large .align-centre}

## Quick setup

Keyword search runs automatically on every site. To also enable local semantic vector search, set `semantic: true` in `docmd.config.json`:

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

When `semantic: true` is enabled, `docmd` auto-installs `docmd-search` and its ONNX peer dependencies if they are missing, and falls back cleanly to keyword search if an environment cannot load vector embeddings.

## Options reference

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Enables or disables search index generation. |
| `semantic` | `boolean` | `false` | Enables offline Int8 vector semantic indexing via `docmd-search`. |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | Curated Hugging Face model ID or custom BYOM repo/local path. |
| `include` / `exclude` | `string[]` | All pages | Glob filters restricting which pages are indexed. |
| `chunkSize` | `number` | `512` | Maximum token chunk length for semantic indexing. |
| `chunkOverlap` | `number` | `64` | Token overlap between adjacent semantic chunks. |

## Keyword search behaviour

- **Lazy client loading**: The minified MiniSearch runtime (`~17.9 KB` raw) and `search-index.json` load only when a reader opens the search dialogue (<kbd>Cmd/Ctrl</kbd>+<kbd>K</kbd>).
- **Deep heading anchors**: Titles rank highest, followed by `H2`/`H3` headings and body prose, with fuzzy typo tolerance and direct section jumping.
- **Zero telemetry**: All search queries execute locally inside the browser.

## Curated semantic models and BYOM

`docmd-search@0.2.1` ships two curated `q8`-quantised models optimised for static hosting and CI runners, while keeping full backwards compatibility with legacy `Xenova/*` models:

| Model ID | Size (`q8`) | Dimensions | Best for |
| :--- | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(default)* | ~22 MB | 384d | Fast English technical documentation |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | 384d | Multilingual sites (200+ languages & code, 32k context) |

### Bring your own model (BYOM)

Pass any Hugging Face ONNX repository ID (`org/model-name`) or local directory path (`./models/my-embedder`) to `plugins.search.model`. Output dimensions are detected automatically at build time.

## Local-first caching in CI

Embedding models download once to `~/.docmd-search/models` and load with zero network requests on subsequent builds. Incremental semantic indexes cache inside `.docmd/`. Cache both paths in GitHub Actions to keep CI builds fast:

```yaml
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-cache-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-cache-${{ runner.os }}-
```

## Excluding pages

Add `noindex: true` to any page's YAML frontmatter to omit it from both keyword and semantic search indexes.

## Related

::: grids
    ::: grid
        ::: tile "docmd-search Library" url:"/search/" icon:"search" description:"Full API, quantisation benchmarks, and custom model guide." /:::
    :::
    ::: grid
        ::: tile "GitHub Action Deployment" url:"../deployment/github-action.md" icon:"upload-cloud" description:"Configure CI caching for incremental builds and semantic models." /:::
    :::
:::
