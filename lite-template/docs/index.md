---
title: "lite-template"
description: "Zero-dependency async EJS-compatible template engine with LRU caching and root path confinement."
---

# lite-template

`lite-template` is a lightweight, zero-dependency asynchronous template engine compatible with familiar EJS syntax. It compiles directly to reusable `AsyncFunction` templates with native `await` support and recursive file includes for Node.js, browsers, and edge runtimes.

## Installation

```bash
npm install lite-template
```

## Quick Start

```ts
import { render, compile } from 'lite-template';

const html = await render('<h1><%= title %></h1>', {
  title: 'Hello <world>'
});
// <h1>Hello &lt;world&gt;</h1>

// Reuse a compiled template function
const template = compile('<p>Welcome, <%= name %>.</p>');
const out = await template({ name: 'Ada' });
```

## Supported Tags

| Tag | Behaviour |
| :--- | :--- |
| `<%= expr %>` | Evaluates `expr` once and HTML-escapes the result. |
| `<%- expr %>` | Evaluates `expr` once and inserts raw HTML without escaping. |
| `<% code %>` | Executes arbitrary JavaScript (supports `await`, loops, and conditionals). |
| `<%_ code %>` | Executes JavaScript and trims preceding spaces and tabs on the same line. |
| `<%# note %>` | Template comment omitted from rendered output. |
| `<%%` / `%%>` | Emits literal `<%` or `%>` delimiters without interpreting them as template tags. |
| `-%>` / `_%>` | Trims one trailing newline (`-%>`) or all following whitespace (`_%>`). |

## Why `lite-template`?

* **Zero Dependencies**: Ships pure ESM TypeScript with no external runtime packages.
* **Single Evaluation**: Expressions inside `<%= %>` and `<%- %>` execute strictly once, avoiding duplicate work on async calls and nested `include()` partials.
* **Built-in Caching**: Compiled template functions use a 512-entry LRU cache, and included files use mtime-validated caching by default.
* **Static Fast-Path**: Templates without `<%` tags or `%%>` escapes skip `AsyncFunction` compilation altogether.
