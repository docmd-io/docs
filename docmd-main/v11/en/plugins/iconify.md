---
title: "Iconify Plugin"
description: "Inline 200,000+ open-source vector icons from Iconify at build time with local disk caching and zero client JavaScript."
type: plugin
---

::: tag "Optional" color:"info" /::: `@docmd/plugin-iconify` extends `docmd`'s built-in Lucide icons with 200,000+ icons from 100+ open-source sets (Material Design Icons, Carbon, Tabler, Solar, Phosphor, Simple Icons). Icons are fetched once at build time, cached in `.docmd/cache/icons/`, and inlined as crisp SVGs with zero runtime JS.

## Quick setup

Install via the CLI (or declare `"iconify": {}` in `docmd.config.json` for automatic installation on build):

```bash
npx @docmd/core add iconify
```

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {
      "enabled": true
    }
  }
}
```

## Options reference

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Enables on-demand Iconify SVG resolution and caching. |

## Icon syntax

Prefix any icon name with `iconify:<collection>:<icon>` (or `iconify:<collection>-<icon>`) inside navigation entries, banners, containers, or the inline `::: icon` container:

```markdown
::: icon iconify:mdi:rocket-launch color:primary /:::
::: callout tip "Verified" icon:"iconify:solar:shield-check-bold"
End-to-end build verification is active.
:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"iconify:carbon:logo-github" /:::
```

Standard icon names without the `iconify:` prefix continue to resolve to built-in Lucide icons.

## Popular icon collections

- **UI & general**: `lucide`, `tabler`, `ph` (Phosphor), `heroicons`, `solar`, `mdi` (Material Design)
- **Developer & brands**: `simple-icons`, `logos`, `carbon`, `octicon`, `devicon`

Browse searchable icon names at [icon-sets.iconify.design](https://icon-sets.iconify.design/).

## Caching and diagnostics

Downloaded SVGs are stored in `.docmd/cache/icons/` so repeat builds work offline. If a network fetch fails during a cold build, a safe placeholder SVG prevents broken layouts. Run `docmd doctor` to verify icon cache health.

## Related

::: grids
    ::: grid
        ::: tile "Icons Overview" url:"../theming/icons.md" icon:"shapes" description:"Compare built-in Lucide icons, inline icons, and Iconify." /:::
    :::
    ::: grid
        ::: tile "Icons Container" url:"../content/containers/icons.md" icon:"sparkles" description:"Embed inline and block icons with custom sizes, colours, and links." /:::
    :::
:::
