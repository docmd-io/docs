---
title: "Tool System"
description: "Create custom tools and use docmd-assistant standard documentation tools with same-origin navigation, protocol-relative URL checks, and SSRF protection."
---

`docmd-assistant` provides an extensible tool execution system that lets models search documentation indexes, read full pages, navigate to same-origin routes or headings, copy code snippets, or invoke custom application actions.

## Defining a Custom Tool

Each `AssistantTool` defines a `name`, `description`, JSON Schema `parameters`, and an `execute` (or `handler`) callback:

```typescript
import type { AssistantTool } from 'docmd-assistant';

const statusTool: AssistantTool = {
  name: 'get_service_status',
  description: 'Retrieve live health status for an API region.',
  parameters: {
    type: 'object',
    properties: {
      region: { type: 'string', enum: ['eu-west', 'us-east', 'ap-south'], description: 'Target region' }
    },
    required: ['region']
  },
  execute: async ({ region }) => {
    const res = await fetch(`/api/status/${encodeURIComponent(region)}`);
    return await res.json();
  }
};
```

## Registering Tools

Register tools during construction or dynamically at runtime:

::: tabs
::: tab "At Initialisation" icon:settings
```typescript
const assistant = new DocmdAssistantEngine({
  tools: [statusTool]
});
```
::: /tab

::: tab "Dynamic Registration" icon:plus-circle
```typescript
assistant.registerTool({
  name: 'open_modal',
  description: 'Open a user interface modal dialogue',
  parameters: {
    type: 'object',
    properties: {
      modalId: { type: 'string' }
    },
    required: ['modalId']
  },
  execute: async ({ modalId }) => {
    document.getElementById(modalId)?.classList.add('visible');
    return { success: true };
  }
});
```
::: /tab
::: /tabs

## Standard Documentation Tools

`createStandardTools(customSearch?, customReader?)` returns four pre-wired documentation tools:

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| `search_documentation` | `{ query: string, version?: string, project?: string }` | Queries your search index (with optional version/project filters) or falls back to DOM heading scanning |
| `read_documentation_page` | `{ path: string }` | Fetches and extracts structured Markdown from same-origin pages or opted-in public external URLs |
| `navigate_to_page` | `{ path: string }` | Navigates to a validated same-origin path or smoothly scrolls to an in-page `#anchor` |
| `copy_code_snippet` | `{ code: string }` | Copies a snippet directly to the clipboard via `navigator.clipboard` |

### Wiring Standard Tools

```typescript
import { DocmdAssistantEngine, createStandardTools } from 'docmd-assistant';

const assistant = new DocmdAssistantEngine({
  tools: createStandardTools(
    // 1. Custom search callback (docmd-search, MiniSearch, Algolia, or API)
    async (query, project, version) => {
      const params = new URLSearchParams({ q: query });
      if (project) params.set('project', project);
      if (version) params.set('version', version);
      const res = await fetch(`/api/search?${params}`);
      return await res.json();
    },
    // 2. Custom page reader callback
    async (path) => {
      const res = await fetch(`/api/page?path=${encodeURIComponent(path)}`);
      if (!res.ok) {
        return { title: 'Not Found', content: `Document not found (status ${res.status}).` };
      }
      const data = await res.json();
      return { title: data.title, content: data.markdown };
    }
  )
});
```

## Search Integration Modes

::: grids
    ::: grid
        ::: tile "docmd Plugin Mode" icon:"puzzle" badge:"Built-in"
        Inside `@docmd/plugin-ai`, `search_documentation` delegates directly to `docmd-search` / MiniSearch (`window.docmdSearch`), supporting workspace project and version filters.
        :::
    :::
    ::: grid
        ::: tile "Custom Search Callback" icon:"search" badge:"Custom"
        Supply `customSearch(query, project, version)` to integrate Algolia, Meilisearch, Fuse.js, or an internal search API.
        :::
    :::
    ::: grid
        ::: tile "DOM Heading Fallback" icon:"code" badge:"Zero-Config"
        Without a custom callback, `search_documentation` scans `<h1>` through `<h4>` headings and `<section>` blocks on the current page.
        :::
    :::
:::

## Security Guards in Built-In Tools

Starting with `v0.1.22` and `v0.1.23`, standard tools ship strict defence-in-depth helpers that are also exported for custom integrations:

### Same-Origin Navigation Guard (`resolveSafeSameOriginUrl`)

`navigate_to_page` validates every target path before mutating `window.location.href` or scrolling to an anchor. It permits strictly same-origin HTTP/HTTPS routes and `#anchor` hashes, rejecting `javascript:`, `data:`, `vbscript:`, protocol-relative `//evil.com` URLs, and cross-origin phishing redirects.

### Protocol-Relative and SSRF Guard (`read_documentation_page` & `isPrivateOrMetadataHost`)

`read_documentation_page` enforces three security checks even when a `customReader` callback is registered:

1. **Origin resolution before delegation**: Resolves every input (including protocol-relative paths such as `//internal.example.com/secret`) against `window.location.origin` before checking whether the target is external.
2. **Opt-in external fetching**: External origins are rejected unless `fetchExternalUrls: true` is configured on the engine (`engine.isFetchExternalUrlsEnabled()`). External browser fetches automatically send `credentials: 'omit'` and `referrerPolicy: 'no-referrer'`.
3. **Private, loopback, and metadata blocking**: `isPrivateOrMetadataHost()` blocks `localhost`, `*.localhost`, `*.local`, `*.internal`, `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, CGNAT `100.64.0.0/10`, IPv6 loopback/ULA/link-local/IPv4-mapped ranges, and cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`).

### Structured DOM Extraction

When no `customReader` is supplied, `read_documentation_page` parses `<main>`, `<article>`, or `[role="main"]` into structured Markdown (preserving headings, lists, and language-tagged fenced code blocks while stripping navigation chrome) and caps extracted output at 8,000 characters for predictable token usage.
