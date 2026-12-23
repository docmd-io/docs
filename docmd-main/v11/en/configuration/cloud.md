---
title: "Cloud Relay"
description: "Connect your static documentation site to Cloud Relay using the top-level cloud configuration key with BYOK provider credentials."
type: guide
---

Top-level `cloud` configuration connects your static `docmd` site to **[Cloud Relay](https://cloud.docmd.io)** so readers get a grounded AI assistant without deploying or maintaining backend servers. Your AI provider API keys are encrypted in Cloud Relay (BYOK), domain-restricted to your configured origins, and never exposed in client-side bundles.

![Cloud Relay AI assistant architecture](/assets/images/blog/ai-assistant-setup.webp){.size-large .align-centre}

## Minimal configuration

Create a project in [cloud.docmd.io](https://cloud.docmd.io), add your AI provider key (OpenAI, Anthropic, Google Gemini, Groq, OpenRouter, or any supported provider via `aiplug`), and paste your project ID into `docmd.config.json`:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

When `cloud.projectId` and `cloud.assistant` are set, `docmd` activates `@docmd/plugin-ai` automatically and routes queries to `https://api.docmd.io/v1/ai/chat` with grounded context from your site's search index.

::: callout tip "Opt-in asset loading" icon:sparkles
If `cloud.assistant` is `false` (the default) and `plugins.ai` is not configured, `docmd` emits zero AI assistant scripts or stylesheets to your build.
:::

## Configuration options

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `cloud.projectId` | `string` | `""` | Project identifier issued by [cloud.docmd.io](https://cloud.docmd.io) (legacy alias `siteId`). |
| `cloud.assistant` | `boolean \| object` | `false` | Set `true` for defaults, or pass an options object to customise prompts, position, thinking mode, or endpoint. |
| `cloud.assistant.thinking` | `boolean \| string` | `false` | Controls model reasoning / thinking tokens. Disabled (`false`) by default for fast answers; set `true` or `"low" \| "medium" \| "high"` to opt in. |
| `cloud.assistant.endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | Override the relay URL when routing through a custom proxy or self-hosted server. |
| `cloud.assistant.greeting` | `string` | Default greeting | Opening message shown inside the assistant chat card. |
| `cloud.assistant.placeholder` | `string` | Default placeholder | Input field placeholder text. |
| `cloud.assistant.suggestions` | `string[]` | `[]` | Quick-start prompt chips displayed before the first message. |
| `cloud.assistant.systemPrompt` | `string` | Built-in grounded prompt | Custom instructions appended to the assistant system prompt. |
| `cloud.assistant.position` | `string` | `"bottom-center"` | Floating trigger placement when not docked in the Default template TOC rail (`"bottom-center"`, `"bottom-right"`, `"bottom-left"`). |

## Customising assistant behaviour

Pass an object to `cloud.assistant` to customise suggestions, enable thinking mode on reasoning models, or adjust rate limits:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "Ask anything about our API or SDKs.",
      "suggestions": [
        "How do I authenticate API requests?",
        "Show a webhook verification example"
      ]
    }
  }
}
```

## Origin governance and analytics

In the Cloud Relay portal, each project lets you:

- **Restrict allowed domains**: only requests originating from your listed domains (plus localhost during development) are accepted.
- **Inspect unified analytics**: view total queries, average latency, top asked documentation pages, and project-tagged query logs across up to 5 free workspaces.
- **Test provider connections**: verify your BYOK API key and selected model directly from the project Configuration tab before publishing.

## Related

::: grids
    ::: grid
        ::: tile "AI Assistant Plugin" url:"../plugins/ai.md" icon:"sparkles" description:"Full options reference, self-hosted BYOK server setup, and retrieval pipeline." /:::
    :::
    ::: grid
        ::: tile "aiplug Library" url:"/aiplug/" icon:"plug" description:"Browse all 434+ official AI providers supported by Cloud Relay." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay Portal" url:"https://cloud.docmd.io" icon:"external-link" description:"Create a free project, link your BYOK key, and view analytics." /:::
    :::
:::
