---
title: "embed-lite"
description: "Zero-dependency static URL-to-HTML embed parser for 22 media and developer platforms."
---

# embed-lite

`embed-lite` converts standard URLs from 22 popular media, social, and developer platforms into clean, responsive HTML embeds — with zero network requests, zero oEmbed API keys, and zero external dependencies.

## Installation

```bash
npm install embed-lite
```

## Quick Start

```js
import { embed } from 'embed-lite';

const result = embed('https://www.youtube.com/watch?v=dQw4w9WgXcQ', {
  className: 'video-embed',
  privacyMode: true
});

if (result) {
  console.log(result.html);
}
```

## `embed(url, options?)`

Returns `{ html: string }` when the URL matches a supported provider, or `null` for unsupported, malformed, or unsafe URLs.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `className` | `string` | `undefined` | Escaped CSS class added to the generated `<iframe>` or `<blockquote>`. |
| `privacyMode` | `boolean` | `false` | Uses `youtube-nocookie.com` for YouTube, appends `?dnt=1` for Vimeo, and sets `data-dnt="true"` on X/Twitter embeds. |
