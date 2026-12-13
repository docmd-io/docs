---
title: "Analytics Plugin"
description: "Integrate privacy-first or product analytics (GA4, Plausible, Umami, Cloudflare, PostHog, Fathom, Simple Analytics, Clarity) with unified automatic event tracking."
---

The `@docmd/plugin-analytics` plugin injects strictly validated analytics scripts into your documentation pages and forwards interaction events (`autoEvents`) automatically across supported providers.

## Supported Providers

Configure one or more providers under `plugins.analytics` in `docmd.config.json`:

| Provider Key | Required Field | Privacy / Notes |
| :--- | :--- | :--- |
| `googleV4` | `measurementId` (`G-...`) | Google Analytics 4 (`gtag.js`). |
| `googleUA` | `trackingId` (`UA-...`) | Legacy Universal Analytics. |
| `plausible` | `domain` | Cookie-free, privacy-first; supports custom self-hosted `src`. |
| `umami` | `websiteId` | Open-source, cookie-free; supports self-hosted `src` and `domains`. |
| `cloudflare` | `token` | Cloudflare Web Analytics beacon. |
| `posthog` | `apiKey` (`phc_...`) | Product analytics; supports EU/self-hosted `apiHost`. |
| `fathom` | `siteId` | Privacy-first analytics; supports custom `src`. |
| `simpleAnalytics` | `true` or `{ collectDnt, hostname }` | Zero-cookie script with optional DNT collection. |
| `clarity` | `projectId` | Microsoft Clarity heatmaps and session insights. |

## Configuration Examples

::: code-group
```json "Plausible"
{
  "plugins": {
    "analytics": {
      "plausible": {
        "domain": "docs.example.com"
      },
      "autoEvents": true
    }
  }
}
```
```json "Umami"
{
  "plugins": {
    "analytics": {
      "umami": {
        "websiteId": "12345678-1234-1234-1234-123456789abc",
        "src": "https://analytics.example.com/script.js"
      }
    }
  }
}
```
```json "Cloudflare"
{
  "plugins": {
    "analytics": {
      "cloudflare": {
        "token": "0123456789abcdef0123456789abcdef"
      }
    }
  }
}
```
```json "PostHog"
{
  "plugins": {
    "analytics": {
      "posthog": {
        "apiKey": "phc_your_project_api_key",
        "apiHost": "https://eu.i.posthog.com"
      }
    }
  }
}
```
```json "Google Analytics 4"
{
  "plugins": {
    "analytics": {
      "googleV4": {
        "measurementId": "G-XXXXXXXXXX"
      }
    }
  }
}
```
:::

## Automatically Tracked Events

When `autoEvents` is enabled (default `true`), `@docmd/plugin-analytics` forwards key documentation interactions to whichever loaded provider supports custom events (`gtag`, `plausible`, `umami.track`, `posthog.capture`):

- **External Outbound Links** (`click_external`): Clicks to external domains.
- **File Downloads** (`download`): Links with `download` attributes or archive/binary extensions.
- **TOC Navigation** (`toc_click`): Jumps using the right-hand Table of Contents.
- **Heading Permalinks** (`permalink_click`): Clicks on heading anchor icons.
- **Search Queries** (`search`): Debounced search terms when `trackSearch` is not disabled.

::: callout info "Strict Input Validation" icon:shield-check
Every provider ID, token, domain, and custom script URL (`https://` only) is strictly validated before script emission to prevent configuration-based script injection.
:::
