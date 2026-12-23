---
title: "Security & HTML Policy"
description: "Configure HTML sanitisation, strict link checks, allowed iframe hosts, and opt-in environment variable exposure in docmd."
type: reference
---

`docmd` enforces a multi-layered security model protecting compiled sites against Cross-Site Scripting (XSS), unsafe embeds, secret leakage, and unverified third-party URLs. Pair these config controls with `docmd doctor` (powered by `lite-audit`) to audit every build before deployment.

## Minimal configuration

```json "docmd.config.json"
{
  "security": {
    "html": "allow",
    "strictLinkSanitizing": true,
    "allowedIframeHosts": [
      "youtube.com",
      "vimeo.com",
      "codesandbox.io",
      "stackblitz.com"
    ],
    "allowEnv": ["DOCS_VERSION", "SITE_STAGE"]
  }
}
```

## Options reference

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `security.html` | `"allow" \| "escape" \| "strip"` | `"allow"` | Controls how raw HTML blocks inside Markdown are handled (legacy alias `htmlPolicy`). |
| `security.strictLinkSanitizing` | `boolean` | `true` | Blocks `javascript:`, `vbscript:`, and unsafe `data:` URLs in Markdown links and containers. |
| `security.allowedIframeHosts` | `string[]` | Built-in embed hosts | Restricts iframe embed origins permitted by `::: embed`. |
| `security.allowEnv` | `string[]` | `[]` | Explicit allowlist of environment variable names readable via `{{ env.* }}` in Markdown. |

## HTML processing policy

| Mode | Behaviour | Recommended use |
| :--- | :--- | :--- |
| `"allow"` *(default)* | Renders raw HTML elements as DOM nodes. | Trusted repositories authoring custom widgets or `layout: blank` pages. |
| `"escape"` | Converts raw HTML tags into safe entities (`&lt;div&gt;`). | Public repositories accepting external pull requests. |
| `"strip"` | Removes raw HTML tags from compiled output completely. | Strict environments requiring pure Markdown output. |

::: callout warning "Use allow only on trusted repositories" icon:alert-triangle
When `security.html` is `"allow"`, `<script>` tags inside Markdown files execute in readers' browsers. Use `"escape"` or `"strip"` whenever untrusted contributors submit content.
:::

## External link isolation and iframe sandboxing

- **External links**: Every `external:` link and external container action emits `target="_blank" rel="noopener noreferrer"` automatically.
- **Sandboxed embeds**: `::: embed` renders `<iframe>` widgets via `embed-lite` with sandbox restrictions preventing parent DOM access and top-level navigation hijacking.
- **Environment variable allowlist**: Only variables explicitly listed in `security.allowEnv` (or prefixed with `DOCMD_VAR_`) can interpolate into Markdown pages, preventing accidental secret leakage from CI runners.

## Related

::: grids
    ::: grid
        ::: tile "Doctor & Security Audit" url:"../reference/doctor.md" icon:"shield-check" description:"Run static security, CSP, and link audits with docmd doctor and lite-audit." /:::
    :::
    ::: grid
        ::: tile "Environment Variables" url:"../variables/environment-variables.md" icon:"key-round" description:"Safely inject build-time CI variables via DOCMD_VAR_* and security.allowEnv." /:::
    :::
:::
