---
title: "Adding a zero-backend AI assistant to static docs with Cloud Relay"
description: "Connect static documentation on GitHub Pages, Cloudflare, or Netlify to a grounded BYOK AI assistant in five minutes using top-level cloud config."
layout: article
date: "2026-12-22"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "Cloud Relay"]
cover: "/assets/images/blog/ai-assistant-setup.webp"
backLabel: "Back to Blog"
---

Static documentation hosts like GitHub Pages, Cloudflare Pages, and Netlify are cheap, resilient, and fast, yet adding an AI chat assistant usually drags you into spinning up API gateways, rotating secrets, and maintaining proxy servers. **Cloud Relay** removes that backend layer: your Markdown site stays 100% static while your own encrypted AI provider key answers grounded questions over an origin-locked relay.

## Why top-level cloud configuration matters

In `docmd` v0.11, `@docmd/plugin-ai` is opt-in so plain documentation sites ship zero AI scripts or CSS. When you are ready to turn the assistant on, declare a single top-level `cloud` block in `docmd.config.json`:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "Ask anything about our SDK, CLI, or deployment setup.",
      "suggestions": [
        "How do I configure multi-project workspaces?",
        "How does offline semantic search work?"
      ]
    }
  }
}
```

## Connecting your BYOK provider key

::: steps
1. Sign in at [cloud.docmd.io](https://cloud.docmd.io) and create a project for your documentation site.
2. Open the project's **Configuration** tab, add your production domain (for example `docs.acme.dev`), and keep localhost testing enabled only while iterating locally.
3. Choose any official provider supported by `aiplug` (OpenAI, Anthropic, Google Gemini, Groq, DeepSeek, or OpenRouter), select a fast model, paste your API key, and click **Test connection**.
4. Copy the generated `projectId` from the **Integration** panel into your `docmd.config.json` and run `npx @docmd/core build`.
:::

Your provider key is encrypted at rest inside Cloud Relay and never appears in compiled HTML or client JavaScript.

## Tuning response latency with thinking controls

Reasoning models spend extra seconds generating hidden thinking tokens before streaming the first word, which feels sluggish inside a quick documentation lookup popover. `docmd` sets `thinking: false` by default so answers begin streaming immediately.

If your documentation covers dense mathematical proofs or complex architecture debugging where deeper reasoning outweighs speed, opt in explicitly:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": "low"
    }
  }
}
```

## Reviewing real reader questions

Once deployed, open the **Analytics** tab in Cloud Relay to track total queries, average latency, and your top asked documentation pages. Pages that repeatedly trigger similar assistant questions are the clearest signal that a heading, example, or error message in your docs deserves tightening.

## Further reading

- [Cloud Relay Configuration](../configuration/cloud.md)
- [AI Assistant Plugin Reference](../plugins/ai.md)
- [aiplug Provider Directory](/aiplug/)
