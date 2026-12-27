---
title: "Security & Caching"
description: "Path-traversal confinement, circular include protection, and caching behaviour in lite-template."
---

# Security & Caching

`lite-template` guards file-based template includes against directory traversal and infinite recursion while keeping repeated renders fast through bounded caches.

## Path-Traversal Confinement (`options.root`)

When rendering templates from disk with `include()`, pass `options.root` (a single directory path or an array of allowed directories) to prevent partial names such as `../../etc/passwd` from escaping your views directory:

```ts
await render(source, data, {
  filename: '/srv/views/layout.ejs',
  root: '/srv/views'
});
```

Any resolved path outside `root` (or any path containing a null byte `\0`) rejects immediately.

## Circular Include Protection

`lite-template` enforces a maximum include nesting depth of `32`. Circular includes (such as `a.ejs` including `b.ejs` which includes `a.ejs`) reject cleanly rather than exhausting the call stack.

## Caching Behaviour

* **Compiled functions**: Cached in a bounded 512-entry LRU `Map`. Pass `{ cache: false }` to bypass.
* **Included files**: Cached in a bounded 256-entry `Map` validated against file `mtimeMs` and byte `size`, so edits on disk take effect immediately.
* Call `clearCache()` whenever you want to release cached entries explicitly.
