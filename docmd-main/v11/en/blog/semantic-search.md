---
title: "Shipping offline multilingual vector search on GitHub Pages"
description: "Pair MiniSearch keyword matching with compact q8 ONNX embedding models (Arctic-XS 22 MB and Granite Multilingual 93 MB) and zero-network CI caching."
layout: article
date: "2026-12-20"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Search", "Performance"]
cover: "/assets/images/blog/semantic-search.webp"
backLabel: "Back to Blog"
---

Keyword search excels when readers already know the exact flag or function name they need. It struggles when a reader types *"how do I stop crawlers from indexing draft pages"* while your documentation calls that feature `noindex` and `aiBots`. Offline vector search bridges that vocabulary gap without requiring Algolia, hosted vector databases, or runtime API bills.

## Choosing between the two curated models

`docmd-search@0.2.1` trims embedding choices down to two modern `q8`-quantised ONNX models sized specifically for static CI runners:

| Model ID | Size | Languages | Best fit |
| :--- | :---: | :--- | :--- |
| `Snowflake/snowflake-arctic-embed-xs` | ~22 MB | English | English technical docs and fast GitHub Actions builds |
| `onnx-community/granite-embedding-97m-multilingual-r2-ONNX` | ~93 MB | 200+ languages & code | Multilingual workspaces (`en`, `de`, `es`, `zh`, `ja`) |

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

If you maintain domain-specific terminology or a dedicated regional language model, pass any Hugging Face ONNX repository ID (`org/model-name`) or local folder path (`./models/custom-embedder`) directly to `model`. Output dimensions are detected automatically at build time.

## Avoiding repeat model downloads in CI

The most common pitfall with build-time embedding models is re-downloading weights on every pull request. `docmd` solves this in two layers:

1. **Zero-network local-first loading**: Once downloaded into `~/.docmd-search/models`, `docmd-search` checks local files first and loads them with zero Hugging Face HTTP requests (~108 ms warm load for Arctic-XS).
2. **Incremental index caching**: Chunk embeddings and page fingerprints persist inside `.docmd/`, so editing one Markdown page re-embeds only that changed page.

Cache both directories in `.github/workflows/docs.yml`:

```yaml ".github/workflows/docs.yml"
- uses: actions/cache@v4
  with:
    path: |
      .docmd
      ~/.docmd-search/models
    key: docmd-search-${{ runner.os }}-${{ hashFiles('**/docmd.config.*') }}
    restore-keys: |
      docmd-search-${{ runner.os }}-
```

With both caches warm, semantic builds on GitHub Actions stay nearly as fast as plain keyword builds while keeping your deployed output 100% static.

## Further reading

- [Search Plugin Reference](../plugins/search.md)
- [docmd-search Library Docs](/search/)
- [GitHub Action Deployment](../deployment/github-action.md)
