---
title: "Versioning"
description: "Serve multiple documentation releases simultaneously with sticky route switching, status tag badges, and per-version banner or layout overrides."
type: guide
---

Configure `versions` in `docmd.config.json` to publish multiple documentation releases from a single build. The active release compiles to the site root (`/`), older or preview releases compile to `/{id}/`, and switching versions keeps readers on the same page path whenever it exists.

## Directory organisation

::: filetree "Versioned docs"
my-project/
  docs/ # Active release (current)
  docs-v1/ # Previous release
  **docmd.config.json**
:::

## Minimal configuration

```json "docmd.config.json"
{
  "versions": {
    "current": "v2",
    "position": "sidebar-top",
    "all": [
      { "id": "v2", "dir": "docs", "label": "v2.0", "tag": "latest" },
      { "id": "v1", "dir": "docs-v1", "label": "v1.x", "tag": { "text": "LTS", "color": "amber" } }
    ]
  }
}
```

## Options reference

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `versions.current` | `string` | First entry `id` | Release compiled to `/` for canonical SEO routing. |
| `versions.position` | `string` | `"sidebar-top"` | Switcher placement (`"sidebar-top"`, `"sidebar-bottom"`, or `"header"` in Summer/Classic). |
| `versions.all` | `Version[]` | Required | Ordered list of release definitions (alias `list`). |

### Version entry fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Required | Short URL-safe identifier (for example `v2`, `11`, `beta`). |
| `dir` | `string` | `"docs-<id>"` | Source folder path for this release. |
| `label` | `string` | Same as `id` | Display label shown in the switcher dropdown. |
| `tag` | `string \| object` | `undefined` | Status badge (`"beta"`, `"LTS"`, or `{ "text": "beta", "color": "blue" }`; alias `badge`). |
| `navigation` | `NavItem[]` | Local `navigation.json` | Optional per-version sidebar override. |
| `banners` / `layout` | `object` | Root defaults | Optional per-version announcement banner (such as an outdated-docs warning) or layout override. |

## Key behaviours

- **Root SEO route**: The `current` version serves at `/`, while non-current versions serve at `/{id}/`.
- **Sticky route switching**: Switching from `/getting-started/` in `v2` to `v1` navigates straight to `/v1/getting-started/` if that page exists.
- **Auto-compact sibling switchers**: When a version dropdown with a `tag` badge shares a row with the language switcher in `sidebar-top`, the language switcher compacts automatically to its translate icon when horizontal width is tight.
- **Per-version banners**: Attach `banners.top` to older versions to warn readers they are browsing archived docs and link directly back to `/`.

## Related

::: grids
    ::: grid
        ::: tile "Localisation" url:"./localisation/index.md" icon:"languages" description:"Combine versioning with multi-language routing (/{locale}/{version}/)." /:::
    :::
    ::: grid
        ::: tile "Site Banner" url:"./site-banner.md" icon:"megaphone" description:"Show outdated-version notices on archived releases." /:::
    :::
:::
