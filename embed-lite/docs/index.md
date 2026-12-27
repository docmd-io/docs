---
title: "embed-lite"
description: "Zero-dependency static URL-to-HTML embed parser for 22 media, design, developer, and social platforms."
---

# embed-lite

`embed-lite` converts standard URLs from 22 popular media, design, developer, and social platforms into clean, privacy-hardened HTML embeds with zero network requests, zero oEmbed API keys, and zero runtime dependencies.

## Installation

```bash
npm install embed-lite
```

Requires Node.js `>=18.17.0`, or load the bundled browser build directly via CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/embed-lite/dist/embed-lite.global.min.js"></script>
<script>
  const res = embedLite.embed('https://www.youtube.com/watch?v=dQw4w9WgXcQ', {
    privacyMode: true,
    className: 'media-embed'
  });
  if (res) {
    document.getElementById('slot').innerHTML = res.html;
  }
</script>
```

## Quick Start

```ts
import { embed, canEmbed, listProviders } from 'embed-lite';

const url = 'https://www.youtube.com/watch?v=dQw4w9WgXcQ';

if (canEmbed(url)) {
  const result = embed(url, {
    className: 'video-embed',
    privacyMode: true,
    params: { start: 30 }
  });

  if (result) {
    console.log(result.provider); // "YouTube"
    console.log(result.html);     // <iframe class="video-embed" src="https://www.youtube-nocookie.com/embed/..." ...>
  }
}

console.log(listProviders()); // 22 built-in providers
```

## API Reference

### `embed(url, options?)`

Returns `{ html: string; provider: string }` when the URL matches a supported platform, or `null` for unsupported, malformed, or unsafe URLs.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `className` | `string` | `undefined` | Escaped CSS class added to the generated `<iframe>`, wrapper `<div>`, or `<blockquote>`. |
| `privacyMode` | `boolean` | `false` | Uses `youtube-nocookie.com` for YouTube, appends `?dnt=1` for Vimeo, and sets `data-dnt="true"` on X/Twitter embeds. |
| `params` | `Record<string, string \| number>` | `undefined` | Additional query parameters appended to the generated embed URL. |
| `providers` | `EmbedProvider[]` | `undefined` | Optional custom providers evaluated ahead of the built-in set for this call. |

### `canEmbed(url, options?)` & `listProviders()`

* **`canEmbed(url, options?)`**: Returns `true` if `url` is a valid `http:` or `https:` URL matching a supported provider.
* **`listProviders()`**: Returns the display names of all 22 registered built-in providers.

### Custom Providers (`createEmbedder`)

Build an isolated embedder with custom providers checked ahead of the built-in list using the exported security helpers (`isHost`, `escapeAttr`, `escapeHtml`, `IFRAME_PRIVACY_ATTRS`):

```ts
import { createEmbedder, isHost, escapeAttr, IFRAME_PRIVACY_ATTRS } from 'embed-lite';

const custom = createEmbedder([
  {
    name: 'Acme Video',
    match: (url) => isHost(url, 'video.acme.example'),
    generate: (url, opts) => {
      const id = url.pathname.replace(/^\/+/, '');
      if (!/^[a-z0-9_-]+$/i.test(id)) return null;
      const cls = opts?.className ? ` class="${escapeAttr(opts.className)}"` : '';
      return `<iframe${cls} src="https://video.acme.example/embed/${id}" ${IFRAME_PRIVACY_ATTRS}></iframe>`;
    }
  }
]);

const result = custom.embed('https://video.acme.example/launch-demo');
```
