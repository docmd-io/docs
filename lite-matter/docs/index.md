---
title: "lite-matter"
description: "Fast, hardened YAML frontmatter extractor for Markdown and text pipelines."
---

# lite-matter

`lite-matter` is a lightweight drop-in alternative to `gray-matter` for extracting YAML frontmatter from Markdown files. It uses a zero-regex O(1) opening fence check so files without frontmatter return immediately without scanning the document body.

## Installation

```bash
npm install lite-matter
```

## Quick Start

```js
import matter from 'lite-matter';

const { data, content } = matter(`---
title: Getting Started
order: 1
---
# Hello World
`);

console.log(data.title); // "Getting Started"
console.log(content);    // "# Hello World\n"
```

## Highlights

* **Instant Fast-Path**: Plain Markdown files without leading `---` bypass scanning and return `{ data: {}, content }` immediately.
* **LF, CRLF, Empty Blocks & BOM**: Handles Unix/Windows line endings, UTF-8 byte-order marks (`\uFEFF`), and empty `---\n---\n` frontmatter blocks cleanly.
* **Failsafe Behaviour**: Malformed YAML never throws — it returns `{ data: {}, content }` so builds stay resilient.
