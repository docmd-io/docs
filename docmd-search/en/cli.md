---
title: "CLI Reference"
description: "Complete command-line reference for docmd-search: commands, flags, model overrides, environment variables, and exit codes."
---

The `docmd-search` CLI indexes any directory of Markdown, HTML, or text files locally and launches either an interactive terminal search UI or a local browser preview server.

## Usage Syntax

```bash
docmd-search [directory] [options]
```

If `directory` is omitted, `docmd-search` indexes the current working directory (`.`).

## Primary Commands and Modes

### Index and Terminal Search

```bash
docmd-search ./docs
```

Indexes the target directory (skipping unchanged files incrementally) and opens the interactive terminal search UI.

### Index and Browser Preview

```bash
docmd-search ./docs --ui
```

Indexes the target directory and starts a local `docmd` preview server displaying the web search UI. Set `DOCMD_NO_OPEN=1` to keep the server headless without opening a browser tab.

### Interactive Settings Menu

```bash
docmd-search --settings
```

Opens the terminal configuration menu to switch between Arctic Embed XS, Granite 97M Multilingual R2, or a custom BYOM model ID.

### Help and Version

```bash
docmd-search --help
docmd-search --version
```

## Command-Line Flags

| Flag | Alias | Description |
| :--- | :---: | :--- |
| `--ui` | | Starts a local browser preview server after indexing completes |
| `--dev` | | Prints verbose diagnostics (resolved paths, active model, engine, timing) |
| `--model <id>` | | Overrides the embedding model for the current run (curated ID, Hugging Face ONNX repo, or local directory) |
| `--settings` | | Opens the interactive terminal model settings menu |
| `--version` | `-v` | Prints the installed `docmd-search` version |
| `--help` | `-h` | Prints usage syntax and available flags |

## Usage Examples

::: tabs
::: tab "Directory Indexing" icon:folder
```bash
# Index the docs/ folder in your repository
docmd-search ./docs

# Index the current directory
docmd-search .

# Run via npx without global installation
npx docmd-search ./docs
```
::: /tab

::: tab "Web Preview" icon:globe
```bash
# Index and open the browser preview UI
docmd-search ./docs --ui

# Start preview server with verbose diagnostics
docmd-search ./docs --ui --dev

# Headless preview (do not auto-open browser tab)
DOCMD_NO_OPEN=1 docmd-search ./docs --ui
```
::: /tab

::: tab "Model Overrides & BYOM" icon:cpu
```bash
# Use the curated English default (Arctic Embed XS, ~22 MB)
docmd-search ./docs --model Snowflake/snowflake-arctic-embed-xs

# Use the curated Multilingual + Code model (Granite 97M R2, ~93 MB)
docmd-search ./docs --model onnx-community/granite-embedding-97m-multilingual-r2-ONNX

# Bring your own Hugging Face ONNX model
docmd-search ./docs --model Xenova/bge-small-zh-v1.5

# Use a local ONNX model directory offline
docmd-search ./docs --model ./models/my-custom-embedder
```
::: /tab

::: tab "CI/CD Pipelines" icon:git-branch
```bash
# Build static _docmd-search/ assets inside a CI job
docmd-search ./docs
```

Cache `~/.docmd-search/models` in your CI runner so repeated builds load ONNX weights locally with zero Hugging Face network calls.
::: /tab
::: /tabs

## Environment Variables

| Variable | Effect |
| :--- | :--- |
| `DOCMD_NO_OPEN` | When set to `1` or `true`, suppresses automatic browser launch when running with `--ui` |

## Exit Codes

| Exit Code | Meaning |
| :---: | :--- |
| `0` | Success (indexing completed, terminal search exited cleanly, or help/version printed) |
| `1` | Failure (missing peer dependencies, invalid directory, or unrecoverable indexing error) |

## Configuration and Cache Paths

- **Global config**: `~/.docmd-search/config.json` (saved model preference and wizard state)
- **Model weight cache**: `~/.docmd-search/models/` (local-first cached ONNX weights shared across projects)
- **Project config**: `_docmd-search/config.json` (optional per-repository overrides)
- **Index output**: `_docmd-search/` (`manifest.json`, `navigation.json`, and `batches/`)

::: callout info "Optional Peer Dependencies"
Generating embeddings requires `@huggingface/transformers` and `onnxruntime-node`. If either package is missing, the CLI prints the install command and exits with code `1`.
:::
