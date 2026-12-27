---
title: "API & Sandbox"
description: "Compile options, expression evaluation, parser helpers, and security boundaries in lite-mdx."
---

# API & Sandbox

`lite-mdx` exports high-level compilation functions (`compile`, `evaluate`) alongside low-level parser and sandboxed expression helpers for custom Markdown integrations.

## `compile(mdx, options?)`

Returns `{ content, exports, imports }`. Also exported as the default export (`import compile from 'lite-mdx'`).

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `components` | `Record<string, ComponentRenderer \| string>` | `{}` | Map of JSX tag names (including dotted names such as `Tabs.Tab`) to render functions, template strings, or tag name strings. |
| `scope` | `Record<string, any>` | `{}` | Variables exposed to `{expression}` interpolations and prop expressions. |
| `allowUnknownTags` | `boolean` | `true` | Preserves unmapped tags (such as Web Components) as escaped HTML elements instead of failing. |
| `onUnknownComponent` | `function` | `undefined` | Custom fallback renderer `(tagName, props, children) => string`. |
| `evaluateExpressions` | `boolean` | `true` | Enables or disables inline `{...}` text expression evaluation. |

## `evaluate(mdx, scope?)`

Shortcut that compiles `mdx` with `scope` and returns `result.content` directly.

## Parser & Expression Exports

For custom build pipelines, `lite-mdx` also exports:

* **`safeEval(expr, scope)` & `safeEvalResult(expr, scope)`**: Evaluate an expression against a scope dictionary using the zero-eval sandbox.
* **`parseAttributes`, `findNextJsxTag`, `protectFences`, `restoreFences`, `parseImportsAndExports`**: Low-level JSX and ESM extraction primitives.

## Zero-Eval Sandbox Guarantees

`safeEval` and `safeEvalResult` parse and interpret expressions directly via a bounded recursive-descent parser without ever invoking `eval` or `new Function`:

* **Property & Method Allowlist**: Rejects `__proto__`, `constructor`, and `prototype` access, and permits only explicit read-only methods on strings, arrays, and numbers.
* **Complexity Bounds**: Caps expression length at `512` tokens and AST nesting depth at `64` to prevent denial-of-service inputs.
* **Fail-Closed Behaviour**: Unresolved or blocked expressions fail closed and remain untouched in prose rather than leaking host globals or throwing build-breaking errors.
