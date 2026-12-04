---
title: "lite-mdx"
description: "Zero-dependency MDX and JSX compiler for Markdown engines and browsers."
---

# lite-mdx

`lite-mdx` is a zero-dependency MDX/JSX compiler built for static Markdown pipelines and browsers. It compiles JSX components, props, attribute spreads, and inline `{expressions}` to static HTML/Markdown at build time — with zero client runtime required.

## Installation

```bash
npm install lite-mdx
```

## Quick Start

```js
import { compile } from 'lite-mdx';

const mdx = `
export const release = "v0.10";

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
* **Hardened Expression Sandbox**: Blocks `Function.prototype.constructor`, computed-bracket invocation, dynamic `import()`, prototype keys, and state-mutating operators.
