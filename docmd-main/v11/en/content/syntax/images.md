---
title: "Images & Visual Media"
description: "Embed images with built-in sizing, alignment, frame elevation classes, HTML5 figures, responsive galleries, and lightbox zoom."
type: reference
---

Use standard Markdown image syntax to embed visual media. Store images in `assets/images/` (or `public/`) so paths stay consistent across versions and workspaces.

```markdown
![Architecture diagram](/assets/images/architecture.png "Optional tooltip title")
```

![Multi-project workspace illustration](/assets/images/blog/multi-repo-workspaces.webp){.size-medium .align-centre}

In the Default template, Markdown images render border-free with a subtle light elevation shadow (`--image-shadow`) and rounded corners (`--image-border-radius: 12px`).

## Sizing classes

Attach attribute classes inside `{ }` directly after the image to control maximum width:

| Class | Max width | Typical use |
| :--- | :--- | :--- |
| `.size-small` | `300px` | Logos, badges, narrow mobile screenshots |
| `.size-medium` | `500px` | Terminal outputs and focused UI panels |
| `.size-large` | `800px` | Wide architecture diagrams |

```markdown
![Small icon preview](/assets/icon.png){.size-small}
![Terminal capture](/assets/terminal.webp){.size-medium}
![Architecture overview](/assets/diagram.webp){.size-large}
```

## Alignment and frame utilities

Combine alignment and framing classes inside the same attribute block:

| Class | Effect |
| :--- | :--- |
| `.align-centre` / `.align-center` | Centres the image horizontally as a block element |
| `.align-left` / `.float-left` | Floats the image left so prose wraps beside it |
| `.align-right` / `.float-right` | Floats the image right so prose wraps beside it |
| `.no-shadow` | Removes the default `--image-shadow` elevation (useful for transparent logos or flat illustrations) |
| `.with-border` | Adds a crisp 1px border using `--image-border-color` |
| `.with-shadow` | Applies the elevated shadow explicitly across Classic and Summer templates |

```markdown
![Centred transparent diagram](/assets/diagram.svg){.align-centre .no-shadow}
![Framed screenshot](/assets/dashboard.webp){.size-large .with-border}
```

## CSS custom properties

Override image tokens across Default, Classic, and Summer templates in your custom stylesheet:

| Variable | Purpose |
| :--- | :--- |
| `--image-shadow` | Default elevation shadow for body images |
| `--image-border-radius` | Corner radius (default `12px` in Default template) |
| `--image-border-color` | Border colour used by `.with-border` |
| `--image-caption-text` | Text colour for `<figcaption>` captions |
| `--lightbox-bg` / `--lightbox-text` | Backdrop and caption colours inside the zoom modal |

## HTML5 figure captions

Use `<figure>` and `<figcaption>` when an image needs a visible caption below it:

```html
<figure>
  <img src="/assets/diagram.png" alt="Multi-region deployment topology">
  <figcaption>Figure 1: Multi-region static CDN topology.</figcaption>
</figure>
```

## Responsive image galleries

Wrap multiple `<figure>` elements inside `<div class="image-gallery">` to render a responsive grid. Images inside `.image-gallery` gain lightbox zoom automatically:

```html
<div class="image-gallery">
  <figure>
    <img src="/assets/analytics.webp" alt="Analytics dashboard">
    <figcaption>Unified project analytics</figcaption>
  </figure>
  <figure>
    <img src="/assets/settings.webp" alt="Workspace settings">
    <figcaption>BYOK provider configuration</figcaption>
  </figure>
</div>
```

## Lightbox zoom overlays

Add `.lightbox` to any Markdown image to enable click-to-zoom modal viewing. The lightbox script loads conditionally only on pages that use `.lightbox` or `.image-gallery`.

```markdown
![System architecture schematic](/assets/schematic.webp){.lightbox}
```

Clicking a lightbox image opens it centred in a high-resolution modal backed by the [Browser & Events API](../../api/browser.md). Press `Escape`, click the backdrop, or click the close button to dismiss it.

::: callout tip "Alt text for accessibility and AI" icon:sparkles
Write descriptive `alt` text on every image. Screen readers announce it, and `llms.txt` preserves it so AI agents understand what screenshots and diagrams depict.
:::

## Related

::: grids
    ::: grid
        ::: tile "Assets Management" url:"../../theming/assets-management.md" icon:"folder" description:"Organise images across assets/, public/, and shared workspace roots." /:::
    :::
    ::: grid
        ::: tile "Fonts & Branding" url:"../../theming/fonts-branding.md" icon:"palette" description:"Override image, colour, and typography CSS variables." /:::
    :::
:::
