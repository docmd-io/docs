---
title: "API & Theming"
description: "Options, CSS variables, and safety limits for lite-hl."
---

# API & Theming

## `highlight(code, options?)`

```ts
export interface HighlightOptions {
  language?: string;
  mimicHljs?: boolean; // default: true
  maxLength?: number;  // default: 250_000
}
```

* **`mimicHljs`**: Emits `hljs-*` class names compatible with standard Highlight.js stylesheets. Set to `false` for raw token class names (`keyword`, `string`, `comment`, etc.).
* **`maxLength`**: Protects builds from freezing on giant pasted minified bundles by falling back to HTML-escaped plaintext above the character threshold.

## Default Theme Stylesheet

Import the bundled light/dark CSS theme directly:

```js
import 'lite-hl/theme.css';
```

Every token colour is exposed as a CSS custom property (`--lite-hl-comment`, `--lite-hl-string`, `--lite-hl-number`, `--lite-hl-keyword`, `--lite-hl-literal`, `--lite-hl-function`, `--lite-hl-variable`, `--lite-hl-attr`, `--lite-hl-operator`) with automatic `prefers-color-scheme: dark` support.
