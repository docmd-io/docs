---
title: "lite-hl"
description: "Universal, zero-dependency heuristic syntax highlighter for code and Markdown."
---

# lite-hl

`lite-hl` is a zero-dependency heuristic syntax highlighter that tokenises common programming languages, shell scripts, and Markdown without shipping hundreds of language grammar files.

## Installation

```bash
npm install lite-hl
```

## Quick Start

```js
import { highlight } from 'lite-hl';

const { value, language } = highlight('const total = 42; // answer', {
  language: 'js'
});
```

## Smart Codeblock Modes

* **Code Mode (default)**: Highlights comments, strings, numbers, literals (`true`, `false`, `null`, `None`, `nil`), keywords, shell utilities, variables, functions, properties, and operators.
* **Markdown Mode (`markdown`, `md`, `mkd`, `mdx`)**: Highlights headings, inline/fenced code, quotes, lists, emphasis, links, and tags without falsely colouring English prose words.
* **Plaintext Bypass (`plaintext`, `text`, `txt`, `none`, `raw`, `nohighlight`)**: Escapes HTML safely and emits zero `<span>` tags.
