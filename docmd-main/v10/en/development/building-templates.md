---
title: "Building Templates"
description: "Standard architecture for building custom docmd templates with EJS layout slots, descriptor-driven palettes, font presets, and minimal CSS."
---

# Building Templates

A **docmd template** is a standard npm package exporting a `PluginModule` with `capabilities: ['template']`. Templates control HTML layout slots and design tokens while keeping styling lean: one primary CSS bundle plus an optional single lightweight `paletteCss` stylesheet driven by CSS custom properties.

## Required & Optional Package Files

```text
my-docmd-template/
├── package.json                  # Required: package metadata + `docmd` manifest
├── src/
│   └── index.ts                  # Required: PluginDescriptor, templates[], templateAssets[]
├── templates/
│   ├── layout.ejs                # Required for full layouts (or override specific slots only)
│   └── partials/                 # Optional: override only the slots you want to change
│       └── footer.ejs
└── assets/
    ├── css/
    │   ├── my-template.css       # Required: primary template stylesheet
    │   └── my-palettes.css       # Optional: single lightweight palette/font token sheet
    └── js/
        └── my-template.js        # Optional: client behavior script
```

| File | Required | Purpose |
| :--- | :--- | :--- |
| `package.json` | Required | Declares `"type": "module"`, `"exports"`, `"files"`, and the `"docmd"` metadata block |
| `src/index.ts` | Required | Exports `plugin` (`PluginDescriptor`), `templates`, and `templateAssets` |
| `templates/layout.ejs` | Required (full layout) | Main HTML document shell; omitted slots fall back automatically to `@docmd/ui` |
| `assets/css/<name>.css` | Required | Primary template stylesheet injected at priority `10` (or custom priority) |
| `assets/css/<name>-palettes.css` | Optional | Single lightweight CSS custom-property sheet for palettes and fonts, loaded only when active |
| `assets/js/<name>.js` | Optional | Template client script injected in `<body>` |

## 1. Configure `package.json`

Declare your template metadata under the `"docmd"` block so the CLI, installer, and plugin registry can discover your template and its supported palettes:

```json "package.json"
{
  "name": "docmd-template-acme",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "files": ["dist", "templates", "assets"],
  "docmd": {
    "key": "acme",
    "kind": "template",
    "displayName": "Acme",
    "tagline": "Minimal technical documentation layout.",
    "capabilities": ["template"],
    "palettes": ["default", "ocean", "forest"],
    "fonts": ["default", "editorial", "mono"]
  },
  "devDependencies": {
    "@docmd/api": "^0.10.4"
  }
}
```

## 2. Export the Descriptor & Template Hooks

Define `palettes`, `fonts`, and `paletteCss` directly on your `PluginDescriptor` in `src/index.ts`. Never write manual `<link>` tags for palettes inside `layout.ejs` and never split palettes into separate heavy CSS files per theme.

```ts "src/index.ts"
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import type {
  PluginDescriptor,
  PluginModule,
  TemplateHook,
  TemplateAssetHook,
} from '@docmd/api';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const pathOf = (rel: string) => path.resolve(__dirname, rel);

export const plugin: PluginDescriptor = {
  name: 'template-acme',
  capabilities: ['template'],
  palettes: ['default', 'ocean', 'forest'],
  fonts: ['default', 'editorial', 'mono'],
  paletteCss: pathOf('../assets/css/acme-palettes.css'),
};

const templates: TemplateHook[] = [
  { type: 'layout', templatePath: pathOf('../templates/layout.ejs') },
  // Optional: override only the slots you need; all others fall back to @docmd/ui.
  // { type: 'footer', templatePath: pathOf('../templates/partials/footer.ejs') },
];

const templateAssets: TemplateAssetHook[] = [
  {
    type: 'css',
    path: pathOf('../assets/css/acme.css'),
    priority: 10,
    position: 'head',
  },
];

const acmeTemplate: PluginModule & {
  templates: TemplateHook[];
  templateAssets: TemplateAssetHook[];
} = {
  plugin,
  templates,
  templateAssets,
};

export default acmeTemplate;
```

## 3. How Descriptor-Driven Palettes Work

When a site enables your template and configures `theme.palette` or `theme.font`:

1. **HTML attributes**: The docmd generator automatically sets `data-palette="<name>"` and `data-font="<preset>"` on the `<html>` element for every template (official or third-party).
2. **Validation**: If the site configures a palette or font not listed in your descriptor's `palettes` / `fonts` array, docmd emits a clear warning showing your template's supported options.
3. **Zero-cost default**: When `palette` and `font` are `"default"`, docmd skips loading `paletteCss` completely (zero extra HTTP requests).
4. **Automatic priority injection**: When any non-default palette or font is configured, docmd copies `paletteCss` into `assets/template/` and injects it at `maxTemplateCssPriority + 1` (right after your primary CSS, before user `theme.customCss`).
5. **Custom palette objects**: If a user configures `theme.palette: { accent: "#...", accentDark: "#..." }`, docmd injects an inline `:root` / `:root[data-theme="dark"]` override for `--accent-color`, `--link-color`, and `--bg-color`.

### Writing a Minimal `paletteCss` File

Keep all palettes and font presets inside one lightweight stylesheet using CSS custom properties on `:root[data-palette="..."]` and `:root[data-font="..."]`:

```css "assets/css/acme-palettes.css"
:root[data-palette="ocean"] {
  --accent-color: #0284c7;
  --accent-hover: #0369a1;
  --sidebar-bg: #f4f8fc;
}

:root[data-palette="ocean"][data-theme="dark"] {
  --accent-color: #38bdf8;
  --accent-hover: #7dd3fc;
  --sidebar-bg: #0b1120;
}

:root[data-palette="forest"] {
  --accent-color: #059669;
  --accent-hover: #047857;
}

:root[data-palette="forest"][data-theme="dark"] {
  --accent-color: #34d399;
  --accent-hover: #6ee7b7;
}

:root[data-font="editorial"] h1,
:root[data-font="editorial"] h2,
:root[data-font="editorial"] h3 {
  font-family: Georgia, "Iowan Old Style", Palatino, serif;
}
```

## 4. Layout Contract & Automatic Core Features

When authoring `templates/layout.ejs`, keep these hooks intact so plugins, SPA, and multi-project workspaces work seamlessly:

| Requirement | Detail |
| :--- | :--- |
| `<%- themeInitScript %>` | Place inside `<head>` before stylesheets to prevent light/dark flash |
| `<%- pluginHeadScriptsHtml \|\| '' %>` | Injects your `templateAssets` CSS, `paletteCss`, SEO meta tags, and plugin styles |
| `<%- pluginBodyScriptsHtml \|\| '' %>` | Place before `</body>` to inject plugin scripts, search, and AI assistant |
| `customCssFiles` & `customJsFiles` | Render after `pluginHeadScriptsHtml` / `pluginBodyScriptsHtml` so user overrides always win |
| Shared `@docmd/ui` partials | Include via `<%- await include('partials/menubar', ...) %>`, `partials/project-switcher`, `partials/footer`, etc. |
| `<base>` & `docmd-spa-scope` | Injected and canonicalized automatically by `@docmd/core` after rendering; no template boilerplate required |

## 5. Testing Your Template Locally

Point `template` in any test project's `docmd.config.json` to your local template package (or link it with `pnpm` / `npm link`):

```json "docmd.config.json"
{
  "title": "Template Test",
  "template": "./my-docmd-template",
  "theme": {
    "palette": "ocean",
    "font": "editorial",
    "appearance": "system"
  }
}
```

Verify all of the following before publishing:

- Default palette builds with zero extra palette CSS `<link>` tags.
- Non-default palette emits `data-palette="..."` on `<html>` and loads your `paletteCss`.
- Both light and dark modes meet WCAG AA text contrast (>= 4.5:1 body, >= 3:1 large text).
- Cross-template navigation (e.g. a page with `template: "default"` linking to a page with your template) transitions cleanly via `docmd-spa-scope`.
- Mobile viewport (`390px`) has zero horizontal overflow and an accessible navigation drawer.
