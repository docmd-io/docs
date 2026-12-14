---
title: "Landingpage-Layout"
description: "Volle Breite mit erhaltenem Header und Footer fuer Startseiten und Showcases."
---

## Verwendung

Use `layout: landing` (or alias `layout: page`) when you want a full-width canvas while keeping the site's top header, search, theme toggle, and footer intact. Both the left sidebar and right TOC are hidden by default.

```yaml
---
title: "Welcome to Acme Docs"
layout: landing
---

::: hero
# Build fast with Acme
Ship reliable APIs in minutes.
::: button "Get Started" /getting-started/quick-start
:::

::: grids 3
::: tile "Quick Start" url:"/getting-started/quick-start" icon:"rocket"
Up and running in 60 seconds.
:::
::: tile "API Reference" url:"/layouts/reference" icon:"terminal"
Explore every REST endpoint.
:::
::: tile "Blog" url:"/blog/" icon:"newspaper"
Engineering deep dives and release notes.
:::
:::
```

Our own [Blog Index](/blog/) uses `layout: landing` paired with `::: blogs view:grid limit:6 cols:2 filter:true /:::`.

## Integrierte Steuerung

