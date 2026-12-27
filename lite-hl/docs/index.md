---
title: "lite-hl"
description: "Universal, zero-dependency heuristic syntax highlighter for Node.js, browsers, and edge runtimes."
---

# lite-hl

`lite-hl` is a zero-dependency heuristic syntax highlighter that tokenises general-purpose programming languages, shell scripts, and Markdown in a single pass without shipping per-language grammar bundles.

## Installation

```bash
npm install lite-hl
```

## Quick Start

```ts
import { highlight } from 'lite-hl';

const { value, language } = highlight('const total = 42; // answer', {
  language: 'js',
  mimicHljs: true
});
```

## Smart Codeblock Modes

* **Code Mode (default)**: Highlights comments, strings, numbers, literals (`true`, `false`, `null`, `None`, `True`, `False`, `nil`), keywords, shell utilities, variables, functions, properties, and operators.
* **Markdown Mode (`markdown`, `md`, `mkd`, `mdx`)**: Highlights headings, inline and fenced code, blockquotes, list bullets, emphasis, links, and tags without falsely colouring English prose words.
* **Plaintext Bypass (`plaintext`, `text`, `txt`, `none`, `raw`, `nohighlight`, `no-highlight`)**: Escapes HTML safely and emits zero `<span>` tags.
