---
title: "Template SDK"
description: "Author custom docmd templates with defineTemplate(), EJS layout slots, descriptor-driven paletteCss, and conditional TemplateAssetHook."
type: reference
---

A `docmd` template is an npm package exporting a `PluginModule` with `capabilities: ['template']` (using `defineTemplate()` from `@docmd/api`). Templates override only the EJS layout slots they need while falling back cleanly to `@docmd/ui`, and declare colour palettes and font presets through one lightweight `paletteCss` file.

## Package structure

::: filetree "Custom template package"
docmd-template-acme/
  **package.json** # ESM manifest + "docmd" template metadata
  src/
    **index.ts** # defineTemplate() descriptor, templates[], templateAssets[]
  templates/
    layout.ejs # Main HTML shell (or override specific partials only)
    partials/
      footer.ejs # Optional slot override
  assets/
    css/
      acme.css # Primary stylesheet (priority 10)
      acme-palettes.css # Lightweight CSS variable overrides for palettes/fonts
    js/
      acme.js # Optional client behaviour
:::

## Package metadata

Declare your template key, supported palettes, and supported font presets inside `package.json`:

```json "package.json"
{
  "name": "docmd-template-acme",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "files": ["dist", "templates", "assets"],
  "docmd": {
    "key": "acme",
    "kind": "template",
    "displayName": "Acme",
    "capabilities": ["template"],
    "palettes": ["default", "ocean", "forest"],
    "fonts": ["default", "editorial", "mono"]
  },
  "devDependencies": {
    "@docmd/api": "^0.11.0"
  }
}
```

## Exporting the template descriptor

Declare `palettes`, `fonts`, and `paletteCss` on the descriptor rather than hardcoding `<link>` tags in `layout.ejs`. Add `condition` predicates on optional CSS/JS chunks so pages ship only the assets they use:

```typescript "src/index.ts"
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { defineTemplate } from '@docmd/api';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const pathOf = (rel: string) => path.resolve(__dirname, rel);

export default defineTemplate({
  plugin: {
    name: 'template-acme',
    capabilities: ['template'],
    palettes: ['default', 'ocean', 'forest'],
    fonts: ['default', 'editorial', 'mono'],
    paletteCss: pathOf('../assets/css/acme-palettes.css')
  },
  templates: [
    { type: 'layout', templatePath: pathOf('../templates/layout.ejs') }
  ],
  templateAssets: [
    {
      type: 'css',
      path: pathOf('../assets/css/acme.css'),
      priority: 10,
      position: 'head'
    }
  ]
});
```

## Descriptor-driven palettes and fonts

When a user configures `"theme": { "palette": "ocean", "font": "editorial" }`, `docmd` sets `data-palette="ocean"` and `data-font="editorial"` on `<html>` and injects `paletteCss` automatically (omitting `paletteCss` entirely when both remain `"default"`):

```css "assets/css/acme-palettes.css"
:root[data-palette="ocean"] {
  --accent-color: #0369a1;
}

:root[data-theme="dark"][data-palette="ocean"] {
  --accent-color: #38bdf8;
}
```

## Overridable layout slots

Any of the 12 UI slots can be overridden individually; omitted slots inherit from `@docmd/ui`:
`layout`, `404`, `toc`, `navigation`, `footer`, `menubar`, `options-menu`, `project-switcher`, `version-dropdown`, `language-switcher`, `banner`, and `cookie-consent`.

## Local testing

Link or reference your local template inside a test site's `docmd.config.json`, run `npx @docmd/core dev`, and verify across all five frontmatter layouts (`doc`, `reference`, `article`, `landing`, `blank`) and both light and dark modes.

## Related

::: grids
    ::: grid
        ::: tile "Templates Overview" url:"../theming/templates.md" icon:"palette" description:"Explore Default, Classic, and Summer templates and cascade order." /:::
    :::
    ::: grid
        ::: tile "Plugin SDK" url:"./plugins.md" icon:"puzzle" description:"Add custom Markdown containers and build hooks alongside your template." /:::
    :::
:::
