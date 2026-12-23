---
title: "URL Embeds"
description: "Embed YouTube, Vimeo, Figma, CodePen, Gists, and social media cleanly using the built-in embed-lite parser."
type: container
---

The `embed` container transforms supported external URLs into responsive, zero-latency embeds powered by [`embed-lite`](/embed-lite/). Unrecognised URLs fall back cleanly to a styled link button without failing the build.

## Live preview

::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::

## Syntax

`embed` is a self-closing single-line container using canonical `/:::` syntax:

```markdown
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: embed url:"https://www.figma.com/file/..." /:::
```

## Options and attributes

| Attribute | Type | Description |
| :--- | :--- | :--- |
| Positional URL / `url:"..."` | `string` | Absolute URL of the media resource (`link:"..."` also accepted). |
| Supported providers | Built-in | Auto-detects YouTube, Vimeo, TikTok, X, Figma, GitHub Gists, CodePen, Spotify, and more via `embed-lite`. |
| Fallback behaviour | Automatic | Unrecognised URLs render safely as formatted link buttons. |

## Examples

### Fallback link button

```markdown
::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::
```

::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::

## Related

::: grids
    ::: grid
        ::: tile "embed-lite Library" url:"/embed-lite/" icon:"package" description:"See the full list of supported providers and custom embedder API." /:::
    :::
    ::: grid
        ::: tile "Security & Iframe Sandboxing" url:"../../configuration/security.md" icon:"shield" description:"Restrict allowed iframe hosts with security.allowedIframeHosts." /:::
    :::
:::
