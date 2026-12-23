---
title: "LLM Context Plugin"
description: "Automatically generate llms.txt, llms-full.txt, and llms.json on every docmd build so ChatGPT, Claude, Cursor, and Perplexity can ingest clean documentation Markdown."
---

`docmd` automatically generates `/llms.txt`, `/llms-full.txt`, and `/llms.json` at the root of your compiled `site/` directory on every build via `@docmd/plugin-llms` (**enabled by default**, zero setup required). Set top-level [`url`](../configuration/index.md) in `docmd.config.json` so canonical absolute URLs are emitted for AI search engines, Cursor, Claude, and ChatGPT.

## Generated Output Assets

During site compilation, three files are placed at the build output root:

* `llms.txt`, Structured overview listing page titles, descriptions, and canonical URLs.
* `llms-full.txt`, Complete documentation context with raw Markdown bodies appended to each entry.
* `llms.json`, Machine-readable JSON manifest containing typed metadata (title, URL, description, priority).

Discovery `<link>` tags are automatically injected into page `<head>` headers.

## Configuration Options

Configure LLM context parameters in `docmd.config.json`:

| Option | Type | Default | Technical Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Enable or disable LLM context file generation. |
| `fullContext` | `boolean` | `true` | Generate `llms-full.txt` containing full Markdown bodies. |
| `maxTokenLimit` | `number` | `null` | Optional character/token ceiling for context bundle outputs. |
| `i18n` | `boolean` | `false` | Write per-locale files (`llms.<locale>.txt`) alongside the default set. |

### Global Configuration Example

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "llms": {
      "fullContext": true,
      "i18n": false
    }
  }
}
```

## Default Locale Behaviour

By default, the plugin generates unsuffixed files (`llms.txt`, `llms-full.txt`, `llms.json`) for the **default locale**. This maintains compatibility with AI tools expecting standard root filenames.

For single-locale sites, a single set of root files is produced. For multi-locale sites, default-locale content is served at the unsuffixed root paths.

## Multi-Locale Context Bundles

To generate dedicated context files for secondary languages, set `i18n: true`:

```json "docmd.config.json"
{
  "plugins": {
    "llms": {
      "i18n": true
    }
  }
}
```

When enabled, the build output includes:

```text
site/llms.txt  # Default locale (unsuffixed)
site/llms-full.txt  # Default locale (unsuffixed)
site/llms.json  # Default locale (unsuffixed)
site/llms.de.txt  # German locale (suffixed)
site/llms-full.de.txt  # German locale (suffixed)
site/llms.zh.txt  # Chinese locale (suffixed)
site/llms-full.zh.txt  # Chinese locale (suffixed)
```

The default locale retains unsuffixed paths so external integrations continue functioning smoothly.

## Security & Sanitisation

All user-controlled strings (titles and descriptions) undergo strict sanitisation prior to bundle output:

* **Link Integrity**: Markdown control characters (`` ` ``, `[`, `]`, newlines) in page titles are escaped to prevent broken `[title]\(target-path\)` syntax.
* **CSV/Spreadsheet Injection Defence**: Strings starting with `=`, `+`, `-`, or `@` are prepended with a single quote (`'`) to neutralise cell formula execution.

## Excluding Content Pages

To exclude internal notes, draft pages, or security-sensitive documents from AI context files, set `llms: false` in [Page Frontmatter](../content/frontmatter.md):

```yaml
---
title: "Internal Release Checklist"
llms: false # Excludes page from llms.txt and llms-full.txt
---
```

Excluded pages remain visible in standard HTML output and local site search.

::: callout tip "Structured Knowledge Graphs" icon:cpu
For deeply structured AI context graph bundles (including typed concept graphs and node visualisations), pair this plugin with the [OKF Bundle Plugin](./okf.md).
:::