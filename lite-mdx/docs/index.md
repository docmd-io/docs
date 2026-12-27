---
title: "lite-mdx"
description: "Zero-dependency static MDX and JSX compiler for Markdown engines and browsers."
---

# lite-mdx

`lite-mdx` is a zero-dependency MDX and JSX compiler built for static Markdown pipelines, Node.js, browsers, and edge workers. It compiles JSX components, props, `{...spread}` attributes, and inline `{expressions}` to static HTML or Markdown at build time with zero client runtime required.

## Installation

```bash
npm install lite-mdx
```

## Quick Start

```ts
import { compile } from 'lite-mdx';

const mdx = `
export const release = "v0.11";

# Welcome to {release}

<Callout tone="info" title="Heads up">
  Compiled statically with zero browser runtime.
</Callout>
`;

const { content, exports } = compile(mdx, {
  components: {
    Callout: (props, children) =>
      `<aside class="callout ${props.tone}"><strong>${props.title}</strong>${children}</aside>`
  }
});
```

## Highlights

* **Zero Runtime Overhead**: Plain Markdown files without JSX, braces, or ESM declarations bypass parsing in O(1).
* **Fence-Safe**: Frontmatter, fenced code blocks (backticks and tildes), inline code, HTML comments, `<script>`, and `<style>` blocks are preserved verbatim.
* **Quote & Brace Aware**: Handles `>` inside quoted string props and brace expressions such as `<Card title="a > b" show={x > 0} />`.
* **Zero-Eval Expression Sandbox**: Uses a recursive-descent expression parser and evaluator without ever calling `eval` or `new Function`, eliminating sandbox escapes by design.
