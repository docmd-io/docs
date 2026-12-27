---
title: "API & Options"
description: "API reference for compile(), render(), escapeHtml(), and clearCache() in lite-template."
---

# API & Options

`lite-template` exports `render`, `compile`, `escapeHtml`, and `clearCache` as both named exports and properties on the default export.

## `render(template, data?, options?)`

Compiles (or retrieves from cache) an EJS-style template string and renders it asynchronously with the supplied `data`.

```ts
import { render } from 'lite-template';

const html = await render(
  '<%- await include("header") %><main><%= body %></main>',
  { body: 'Ready' },
  {
    filename: '/app/views/page.ejs',
    root: '/app/views'
  }
);
```

## `compile(template, options?)`

Returns a reusable async function `(data?) => Promise<string>`.

```ts
import { compile } from 'lite-template';

const fn = compile('<li><%= item %></li>');
const output = await fn({ item: 'First' });
```

## `TemplateOptions`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `filename` | `string \| null` | `null` | Absolute path of the current template; enables relative `include()` calls. |
| `root` | `string \| string[]` | `undefined` | Confines `include()` paths strictly within the given directory or directories. |
| `cache` | `boolean` | `true` | Enables LRU compiled-function caching and mtime-validated partial file caching. |
| `debug` | `boolean` | `false` | Prints generated template JavaScript to `stderr` if compilation fails. |
| `includer` | `function` | `undefined` | Custom virtual resolver `(name, parentFilename) => { template, filename? } \| null`. |
| `preprocessor` | `function` | `undefined` | Transforms raw included file contents prior to compilation. |

## Helpers

* **`escapeHtml(value)`**: Fast single-pass HTML escaper (`&`, `<`, `>`, `"`, `'`) with a zero-allocation fast-path when no special characters are present.
* **`clearCache()`**: Flushes both the compiled template cache and the partial file cache.
