---
title: "Configuration"
description: "Configure docmd-search across defaults, global config, project config, CLI flags, BYOM models, CI caches, and docmd.config.json."
---

`docmd-search` resolves settings through a four-tier hierarchy, merging built-in defaults, global user preferences, per-project overrides, and command-line flags.

## Configuration Resolution Order

Settings merge in order of increasing precedence:

1. **Defaults**: Built-in `DEFAULT_CONFIG` values.
2. **Global Config** (`~/.docmd-search/config.json`): User-wide model selection saved by the setup wizard or `--settings`.
3. **Project Config** (`_docmd-search/config.json`): Per-repository settings stored inside your project directory.
4. **CLI Flags / Programmatic Overrides**: Runtime overrides passed via `--model` or `indexDirectory()` options.

## Default Configuration Schema

```json
{
  "model": "Snowflake/snowflake-arctic-embed-xs",
  "chunkSize": 256,
  "chunkOverlap": 32,
  "include": ["**/*.md", "**/*.txt", "**/*.html"],
  "exclude": [
    "**/node_modules/**",
    "**/dist/**",
    "**/build/**",
    "**/site/**",
    "**/.git/**",
    "**/_docmd-search/**",
    "**/.cache/**",
    "**/.next/**",
    "**/.nuxt/**",
    "**/coverage/**",
    "**/.svn/**",
    "**/.hg/**",
    "**/vendor/**"
  ],
  "outDir": "_docmd-search",
  "incremental": true,
  "topK": 10
}
```

## Available Options

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `model` | `string` | `"Snowflake/snowflake-arctic-embed-xs"` | Curated model ID, legacy model ID, custom Hugging Face ONNX repo ID, or local model path |
| `chunkSize` | `number` | `256` | Maximum tokens per document chunk |
| `chunkOverlap` | `number` | `32` | Token overlap retained between neighbouring chunks |
| `include` | `string[]` | `["**/*.md", "**/*.txt", "**/*.html"]` | Glob patterns for files to index |
| `exclude` | `string[]` | *(see defaults above)* | Glob patterns for excluded files and directories |
| `outDir` | `string` | `"_docmd-search"` | Output directory relative to the project root |
| `incremental` | `boolean` | `true` | Skips unchanged files using Git + `mtime`/size checks when the model has not changed |
| `topK` | `number` | `10` | Maximum number of results returned per query |

## Global Configuration File

Stored at `~/.docmd-search/config.json` and created automatically during first-run setup:

```json "~/.docmd-search/config.json"
{
  "model": "Snowflake/snowflake-arctic-embed-xs",
  "wizardCompleted": true
}
```

Edit global settings interactively at any time:

```bash
docmd-search --settings
```

::: callout tip "Zero-Network Local Model Cache"
Downloaded ONNX weights are cached in `~/.docmd-search/models/<org>/<model>`. Once present on disk, `docmd-search` loads models with `local_files_only: true`, avoiding Hugging Face HEAD/ETag checks and allowing fully air-gapped builds.
:::

## Project Configuration File

Create `_docmd-search/config.json` in your project root to commit project-specific overrides:

```json "_docmd-search/config.json"
{
  "model": "onnx-community/granite-embedding-97m-multilingual-r2-ONNX",
  "chunkSize": 512,
  "chunkOverlap": 64,
  "include": ["docs/**/*.md"],
  "exclude": ["docs/drafts/**", "docs/archive/**"]
}
```

::: callout info "Partial Merging"
Only declare the fields you want to override. Omitted fields inherit from `~/.docmd-search/config.json` or `DEFAULT_CONFIG`.
:::

## Command-Line Overrides

Pass `--model` to override the embedding model for a single run without modifying config files:

```bash
# Built-in multilingual + code model
docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX

# Bring your own Hugging Face ONNX model
docmd-search ./docs --model Xenova/bge-small-zh-v1.5

# Local ONNX model directory
docmd-search ./docs --model ./models/custom-embedder
```

## Curated Models, BYOM, and Legacy Compatibility

All models load in **Int8-quantised (`q8`)** form by default (falling back automatically to `fp32` if a custom repo omits quantised weights).

### Curated Built-in Models

| Model ID | Quantised Size | Dimensions | Pooling | Best For |
| :--- | :---: | :---: | :---: | :--- |
| `Snowflake/snowflake-arctic-embed-xs` *(Default)* | `~22 MB` | 384d | `cls` | Fast English technical documentation |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | `~93 MB` | 384d | `cls` | Multilingual docs (200+ languages, 52 enhanced + code, 32k context) |

### Bring Your Own Model (BYOM)

`getModelProfile()` accepts any valid Hugging Face ONNX repository ID (`org/model-name`) or local path (`./`, `../`, or `/...`). Requirements and automatic behaviours:

- **ONNX graph weights**: The target repository or local folder must include `config.json` and ONNX weights under `onnx/` compatible with `@huggingface/transformers`.
- **Dimension auto-detection**: Actual vector dimensions are read dynamically from the first inference tensor across both sequential and worker-thread pipelines.
- **Automatic re-indexing on model change**: If `manifest.json` records a different `model` ID, `docmd-search` performs a clean re-index instead of mixing incompatible vectors.

### Legacy Model Profiles

Existing configurations referencing older `Xenova/*` models continue to work with zero breaking changes via `LEGACY_MODEL_PROFILES`:

- `Xenova/all-MiniLM-L6-v2` (384d, `mean`, `~22 MB`)
- `Xenova/paraphrase-multilingual-MiniLM-L12-v2` (384d, `mean`, `~118 MB`)
- `Xenova/multilingual-e5-small` (384d, `mean`, `~113 MB`)
- `Xenova/paraphrase-multilingual-mpnet-base-v2` (768d, `mean`, `~270 MB`)

## Chunk Sizing Guide

Choose `chunkSize` based on your documentation structure:

| Document Type | Recommended `chunkSize` | Reason |
| :--- | :---: | :--- |
| Short API References | `128` | High precision for individual flags, parameters, and methods |
| General Documentation | `256` *(Default)* | Balanced precision and surrounding section context |
| Long-Form Guides | `512` | Retains broader narrative context per section vector |
| Technical Manuals | `128-256` | Aligns cleanly with concise headings and fenced code blocks |

::: callout warning "Overlap Consideration"
`chunkOverlap` preserves context across section splits. The default (`32` tokens) prevents key phrases from being cut in half at chunk boundaries.
:::

## docmd Integration

Inside a [docmd](https://docmd.io) site, configure semantic search under `plugins.search` in `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "model": "Snowflake/snowflake-arctic-embed-xs",
      "chunkSize": 512,
      "chunkOverlap": 64
    }
  }
}
```

### Pre-Built Index Hosting

Point `docmd` at a pre-built static index directory to skip embedding during site builds:

```json "docmd.config.json"
{
  "plugins": {
    "search": {
      "semantic": true,
      "indexDir": "_docmd-search"
    }
  }
}
```

When `indexDir` contains a valid `manifest.json`, `docmd` serves the pre-built index files directly.

## Caching Models in CI

Cache `~/.docmd-search/models` alongside `.docmd` in GitHub Actions so semantic builds load cached ONNX weights offline with zero Hugging Face network calls:

```yaml ".github/workflows/deploy.yml"
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-search-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-search-${{ runner.os }}-
```
