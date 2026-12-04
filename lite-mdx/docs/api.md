---
title: "API & Sandbox"
description: "Compile options, expression evaluation, and security boundaries in lite-mdx."
---

# API & Sandbox

## `compile(mdx, options?)`

Returns `{ content, exports, imports }`.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `components` | `Record<string, ComponentRenderer \| string>` | `{}` | Map of JSX tag names (including dotted names such as `Tabs.Tab`) to render functions or static HTML strings. |
| `scope` | `Record<string, any>` | `{}` | Variables exposed to `{expression}` interpolations and prop expressions. Hyphenated keys are safely ignored during JS compilation without throwing. |
| `allowUnknownTags` | `boolean` | `true` | Preserves unmapped tags (such as Web Components) as escaped HTML elements. |
| `onUnknownComponent` | `function` | `undefined` | Custom fallback renderer `(tagName, props, children) => string`. |
| `evaluateExpressions` | `boolean` | `true` | Enables or disables inline `{...}` text expression evaluation. |

## `evaluate(mdx, scope?)`

Shortcut that compiles `mdx` with `scope` and returns `result.content` directly.

## Sandbox Guarantees

`safeEval` and `safeEvalResult` enforce strict read-only expression boundaries:
* Rejects `constructor`, `__proto__`, `prototype`, `eval`, `Function`, `Reflect`, `Proxy`, dynamic `import()`, computed bracket calls (`x['con'+'structor']()`), and mutation operators (`=`, `++`, `--`, `delete`).
* Shadows host globals (`process`, `require`, `globalThis`, `fs`, `Buffer`, `fetch`, `window`, `document`, timers) and refuses to return function references.
* Unresolved or blocked expressions fail closed and remain untouched in prose.
