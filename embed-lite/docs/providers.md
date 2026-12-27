---
title: "Providers & Privacy"
description: "Supported platforms, strict host validation, and privacy attributes in embed-lite."
---

# Providers & Privacy

`embed-lite` ships 22 built-in static URL providers and enforces protocol, hostname, identifier, and attribute-escaping checks before emitting HTML.

## Supported Platforms (22)

| Category | Supported Services |
| :--- | :--- |
| **Video** | YouTube (watch, `youtu.be`, Shorts, timestamps), Vimeo, Loom, Wistia, Dailymotion, Bilibili, Streamable, TikTok, Giphy |
| **Audio** | Spotify, Apple Music, SoundCloud |
| **Developer & Design** | GitHub Gist (sandboxed iframe), CodePen, Figma, Google Drive, Google Maps |
| **Social** | X / Twitter, Instagram, Facebook, LinkedIn, Reddit |

## Security & Privacy Defaults

* **Protocol Allowlist**: Only `http:` and `https:` URLs up to 8,192 characters are accepted; `javascript:`, `data:`, `file:`, `ftp:`, and `ws:` URLs return `null`.
* **Exact Host Matching**: Providers validate strict domain boundaries via `isHost()` so spoofed domains such as `evil-youtube.com` or `netflix.com` (containing `x.com`) are rejected.
* **ID Allowlists & Escaping**: Media identifiers are checked against strict allowlist patterns, and all dynamic attributes are HTML-escaped via `escapeAttr()` to prevent attribute breakout (`CWE-79`).
* **Performance & Privacy**: Third-party iframes emit `loading="lazy"` and `referrerpolicy="strict-origin-when-cross-origin"` automatically via `IFRAME_PRIVACY_ATTRS`, and GitHub Gist iframes run with explicit `sandbox` attributes.
