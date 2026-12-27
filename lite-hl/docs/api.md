---
title: "API & Theming"
description: "Options, return shape, CSS custom properties, and safety limits for lite-hl."
---

# API & Theming

`lite-hl` exposes a single `highlight()` function (plus a default export `{ highlight, getLanguage }` for `highlight.js`-style adapters) and a built-in CSS theme using custom properties.

## `highlight(code, options?)`

Returns `{ value: string; language: string }`.

```ts
export interface HighlightOptions {
  language?: string;
  mimicHljs?: boolean; // default: true
  maxLength?: number;  // default: 250_000
}
```

* **`language`**: Language hint used to select Markdown structural highlighting (`md`, `markdown`, `mkd`, `mdx`) or plaintext bypass (`plaintext`, `text`, `txt`, `none`, `raw`, `nohighlight`, `no-highlight`).
* **`mimicHljs`**: Emits `hljs-*` class names compatible with standard `highlight.js` stylesheets. Set to `false` for raw token class names (`keyword`, `string`, `comment`, etc.).
* **`maxLength`**: Protects builds from stalling on giant pasted minified bundles by falling back to HTML-escaped plaintext above the character threshold.

## Default Theme Stylesheet

Import the bundled light/dark CSS theme directly:

```js
import 'lite-hl/theme.css';
```

Every token colour is exposed as a CSS custom property (`--lite-hl-bg`, `--lite-hl-comment`, `--lite-hl-string`, `--lite-hl-number`, `--lite-hl-keyword`, `--lite-hl-literal`, `--lite-hl-function`, `--lite-hl-variable`, `--lite-hl-attr`, `--lite-hl-operator`, `--lite-hl-punctuation`) with automatic `prefers-color-scheme: dark` support.
