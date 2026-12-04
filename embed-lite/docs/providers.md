---
title: "Providers & Privacy"
description: "Supported platforms, domain validation, and privacy attributes in embed-lite."
---

# Providers & Privacy

## Supported Platforms (22)

* **Video**: YouTube (watch, `youtu.be`, Shorts, timestamps), Vimeo, Loom, Dailymotion, Bilibili, TikTok, Streamable, Wistia.
* **Audio**: Spotify, Apple Music, SoundCloud.
* **Developer & Design**: CodePen, Figma, GitHub Gists (sandboxed iframe), Google Drive, Google Maps.
* **Social & Media**: X / Twitter, Reddit, Instagram, Facebook, LinkedIn, Giphy.

## Security & Privacy Defaults

* **Protocol Allowlist**: Only `http:` and `https:` URLs are accepted; `javascript:`, `data:`, `file:`, `ftp:`, and `ws:` URLs return `null`.
* **Exact Host Matching**: Providers validate strict domain boundaries (`isHost`) so spoofed domains such as `evil-youtube.com` or `netflix.com` (substring of `x.com`) are rejected.
* **ID Allowlists & Escaping**: Video/media identifiers are checked against strict regex patterns, and all attributes are HTML-escaped to prevent attribute breakout (`CWE-79`).
* **Performance & Privacy**: Third-party iframes emit `loading="lazy"` and `referrerpolicy="strict-origin-when-cross-origin"` automatically, and GitHub Gist iframes run with explicit `sandbox` flags.
