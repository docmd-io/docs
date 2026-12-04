---
title: "Local Server & Security"
description: "OpenAI-compatible local HTTP server, CSRF origin protection, body caps, and secret redaction in aiplug."
---

# Local Server & Security

## OpenAI-Compatible Local Server

Start an OpenAI-compatible gateway bound to loopback (`127.0.0.1:3711`) so any OpenAI SDK can target your active `aiplug` transport:

```bash
npx aiplug serve
```

Supported routes include `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, `/v1/images/generations`, `/v1/audio/speech`, `/v1/audio/transcriptions`, `/v1/models`, `/v1/providers`, and `/healthz`.

## Built-in Security Controls

* **Loopback-Origin CSRF Protection**: Requests carrying a browser `Origin` header from external websites receive `403 origin_not_allowed` by default (`allowExternalOrigins: false`), preventing drive-by web pages from draining local API keys.
* **Request Body Limits**: Enforces default limits (`10 MiB` for JSON endpoints, `25 MiB` for multipart audio uploads) and returns `413 payload_too_large` on oversized payloads.
* **Lossless Binary Uploads**: `/v1/audio/transcriptions` parses multipart fields directly on raw `Buffer` slices without UTF-8 conversion.
* **Automatic Secret Redaction**: `AIPlugError` and `redactString()` scrub Bearer/Basic tokens, cookies, URL credentials, and provider API keys (`sk-`, `AIza`, `gsk_`, `hf_`, `pplx-`, `r8_`, `fw_`, `AKIA`, `ghp_`, `gho_`, `xox*`) from messages, stacks, causes, and details.
