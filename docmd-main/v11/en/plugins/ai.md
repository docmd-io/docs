---
title: "AI Assistant Plugin"
description: "Configure the opt-in RAG documentation assistant via top-level cloud (Cloud Relay) or self-hosted BYOK endpoints, with thinking mode controls."
type: plugin
---

::: tag "Bundled (Opt-in)" color:"info" /::: `@docmd/plugin-ai` (powered by [`docmd-assistant`](/assistant/) and [`aiplug`](/aiplug/)) adds a grounded Retrieval-Augmented Generation (RAG) chat assistant to your documentation. It emits zero client assets unless configured via top-level `cloud` or `plugins.ai`.

## Quick setup

### Static sites via Cloud Relay (Recommended)

Configure top-level `cloud` in `docmd.config.json` with your project ID from [cloud.docmd.io](https://cloud.docmd.io):

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

See the [Cloud Relay guide](../configuration/cloud.md) for creating a project, restricting allowed origins, and storing encrypted BYOK keys.

### Self-hosted server (BYOK environment variables)

When hosting with `docmd serve` or Node.js/Docker, set your provider and model under `plugins.ai` and supply your API key through server environment variables (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, or `AI_API_KEY`):

```json "docmd.config.json"
{
  "plugins": {
    "ai": {
      "assistant": true,
      "provider": "openai",
      "model": "gpt-4o-mini",
      "thinking": false
    }
  }
}
```

## Options reference

All options below work under either `cloud.assistant` (when passed as an object) or `plugins.ai`:

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` / `assistant` | `boolean` | `false` | Enables the AI assistant client and UI. |
| `projectId` | `string` | `""` | Cloud Relay project ID (prefer top-level `cloud.projectId`). |
| `endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | Chat API URL (auto-set when `projectId` is present). |
| `thinking` | `boolean \| string` | `false` | Controls reasoning/thinking tokens (`false`, `true`, `"none"`, `"minimal"`, `"low"`, `"medium"`, `"high"`; alias `reasoning`). Disabled by default for fast responses. |
| `provider` | `string` | `"openai"` | Self-hosted `aiplug` provider ID (`openai`, `anthropic`, `gemini`, `groq`, `deepseek`, `ollama`, etc.). |
| `model` | `string` | Provider default | Target model identifier. |
| `position` | `string` | `"bottom-center"` | Floating trigger placement on templates without a TOC dock (`"bottom-center"`, `"bottom-right"`, `"bottom-left"`). |
| `greeting` | `string` | Default greeting | Initial welcome line shown in the chat popover. |
| `placeholder` | `string` | Default placeholder | Input prompt placeholder text. |
| `suggestions` | `string[]` | `[]` | Starter question chips shown before the first message. |
| `systemPrompt` | `string` | Built-in prompt | Custom instructions appended to the grounded system prompt. |
| `contextLimit` | `number` | `5` | Maximum search chunks supplied per query. |
| `captcha` | `boolean` | `true` | Enables lightweight proof-of-work anti-bot protection before dispatching queries. |
| `rateLimit` | `object` | `{ maxRequests: 10, windowMs: 60000 }` | Per-client sliding window rate limit. |
| `fetchExternalUrls` | `boolean` | `false` | Allows fetching external HTTP/HTTPS docs links (alias `allowExternalUrls`; governed by Cloud Relay project policy when using Cloud Relay). |
| `messageActions` | `boolean` | `false` | Displays copy/retry action controls on assistant messages. |

## Retrieval pipeline and history compaction

1. **Targeted search**: Runs a single `search_documentation` query against your local search index.
2. **Authoritative page read**: Reads the highest-ranked page via `read_documentation_page` and verifies link existence before citing URLs.
3. **Background compaction**: Conversations longer than six turns compact earlier messages into concise factual summaries so requests stay fast and within payload limits.

## Security and credential isolation

Provider API keys are never embedded in static HTML or client JavaScript bundles. Credentials live exclusively encrypted at rest inside Cloud Relay or inside server-side environment variables on your self-hosted runtime.

## Related

::: grids
    ::: grid
        ::: tile "Cloud Relay Configuration" url:"../configuration/cloud.md" icon:"cloud" description:"Connect static sites with zero backend infrastructure." /:::
    :::
    ::: grid
        ::: tile "docmd-assistant Library" url:"/assistant/" icon:"bot" description:"Standalone assistant runtime, tool protocol, and provider adapters." /:::
    :::
    ::: grid
        ::: tile "aiplug Library" url:"/aiplug/" icon:"plug" description:"Browse all 434+ official AI providers supported by docmd." /:::
    :::
:::
