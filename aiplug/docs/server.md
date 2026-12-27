---
title: "Local Server & Security"
description: "OpenAI-compatible local HTTP gateway, loopback Host and Origin protection, body caps, config permissions, and secret redaction in aiplug."
---

# Local Server & Security

`aiplug` includes a loopback-bound OpenAI-compatible HTTP gateway so any OpenAI SDK, editor extension, or local script can switch across 430+ providers without changing application code.

## OpenAI-Compatible Local Gateway

Configure an active transport and start the gateway on `127.0.0.1:3711`:

```bash
npx aiplug init
npx aiplug transport add anthropic
npx aiplug transport use anthropic
npx aiplug serve
```

Point any OpenAI client at the local gateway:

```ts
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'http://127.0.0.1:3711/v1',
  apiKey: 'local'
});
```

Supported routes include `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, `/v1/images/generations`, `/v1/audio/speech`, `/v1/audio/transcriptions`, `/v1/models`, `/v1/providers`, `/v1/providers/search`, `/v1/providers/:slug`, `/v1/providers/:slug/models`, `/v1/detect`, and `/healthz`.

## Built-in Security Controls

* **Loopback `Host` Header Protection**: Rejects non-loopback `Host` headers with `403 host_not_allowed` by default to prevent DNS rebinding attacks against local gateways.
* **Loopback-Origin CSRF Protection**: Requests carrying a browser `Origin` header from external websites receive `403 origin_not_allowed` by default (`allowExternalOrigins: false`), preventing drive-by web pages from draining local API keys.
* **Restricted Config Permissions**: Global CLI configuration directories are created with mode `0700` and `config.json` is written with mode `0600` on POSIX systems.
* **Request Body Limits**: Enforces default limits (`10 MiB` for JSON endpoints, `25 MiB` for multipart audio uploads) and returns `413 payload_too_large` on oversized payloads.
* **Lossless Binary Uploads**: `/v1/audio/transcriptions` parses multipart fields directly on raw `Buffer` slices without UTF-8 conversion.
* **Automatic Secret Redaction**: `AIPlugError` and `redactString()` scrub Bearer and Basic tokens, cookies, URL credentials, and provider API keys (`sk-`, `AIza`, `gsk_`, `hf_`, `pplx-`, `r8_`, `fw_`, `AKIA`, `ghp_`, `gho_`, `xox*`) from messages, stacks, causes, and details.
