---
title: "API & Security"
description: "Return shape, prototype-pollution stripping, and YAML alias limits in lite-matter."
---

# API & Security

## `matter(input: string): MatterResult`

```ts
export interface MatterResult {
  data: Record<string, any>;
  content: string;
}
```

Both named (`import { matter } from 'lite-matter'`) and default (`import matter from 'lite-matter'`) exports are provided.

## Built-in Security Guards

* **Prototype-Pollution Stripping**: Recursively strips `__proto__`, `constructor`, and `prototype` keys from all parsed YAML objects and nested arrays.
* **YAML Alias Bomb Limit**: Caps YAML alias expansion at `maxAliasCount: 32` to defeat Billion Laughs memory-exhaustion payloads.
* **Plain-Object Root Enforcement**: Non-object YAML roots (such as a bare string or top-level array) are normalised to `{}` so callers can rely on `result.data` always being a plain record.
