---
title: "Running a multi-project docs hub with workspaces, versions, and i18n"
description: "Combine workspace projects, release versioning, multi-locale fallbacks, tag badges, and hidden live demos inside a single docmd repository."
layout: article
date: "2026-12-10"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Architecture", "Workspaces", "i18n"]
cover: "/assets/images/blog/multi-repo-workspaces.webp"
backLabel: "Back to Blog"
---

Documentation rarely stays one neat product forever. As soon as you ship a CLI, two SDKs, and companion libraries, teams either split into disconnected subdomains (breaking navigation and search) or stitch reverse-proxy rules across five separate CI pipelines. `docmd` handles the entire multi-project hub natively in one repository and one `site/` build.

## Structuring the root workspace

`docs.docmd.io` itself runs on this exact pattern: one root `docmd.config.json` mounts the core documentation at `/`, companion libraries under `/search`, `/assistant`, `/lite-audit`, and `/aiplug`, and live template showcases under `/templates/*`:

```json "docmd.config.json"
{
  "template": "default",
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "title": "docmd", "prefix": "/", "src": "docmd-main" },
        { "title": "docmd search", "prefix": "/search", "src": "docmd-search" }
      ],
      "Libraries": [
        { "title": "lite-audit", "prefix": "/lite-audit", "src": "lite-audit" },
        { "title": "aiplug", "prefix": "/aiplug", "src": "aiplug" }
      ],
      "Templates": [
        { "title": "Default", "prefix": "/templates/default", "src": "templates/default" },
        { "title": "Default: Indigo", "prefix": "/templates/default-indigo", "src": "templates/default-indigo", "hidden": true }
      ]
    }
  }
}
```

Three small details keep large workspaces calm for readers:

- **Grouped project switcher**: Organises related products under headings (`Core`, `Libraries`, `Templates`) instead of one flat list.
- **Clean names by default (`showPath: false`)**: Hides raw `/prefix` paths inside the dropdown unless you opt in with `showPath: true`.
- **Hidden sub-projects (`hidden: true`)**: Lets you host live palette demos or internal sandboxes that compile cleanly into `site/` without cluttering the switcher menu.

## Layering versions and locales inside the core project

Sub-projects inherit root defaults (`cloud`, `layout.banners`, shared `assets/`) and add their own `versions` and `i18n` inside their local `docmd.config.json`:

```json "docmd-main/docmd.config.json"
{
  "versions": {
    "current": "11",
    "position": "sidebar-top",
    "all": [
      { "id": "11", "dir": "v11", "label": "v0.11.0", "tag": "latest" },
      { "id": "10", "dir": "v10", "label": "v0.10.0" }
    ]
  },
  "i18n": {
    "default": "en",
    "position": "sidebar-top",
    "locales": [
      { "id": "en", "label": "English" },
      { "id": "de", "label": "Deutsch" },
      { "id": "es", "label": "Español" },
      { "id": "zh", "label": "中文" }
    ]
  }
}
```

When a version dropdown carries a `tag` badge beside a language switcher on the same sidebar row, `docmd`'s auto-compact switcher folds the language selector cleanly to its translate icon whenever horizontal width gets tight, expanding the full list on click.

## Fast incremental builds across 20+ projects

With `.docmd/` incremental caching enabled by default, changing one guide inside `docmd-main` skips recompiling untouched library projects and template demos automatically. Run `npx @docmd/core doctor` after restructuring to verify every cross-project link in a single pass.

## Further reading

- [Multi-Project Workspaces](../configuration/workspaces.md)
- [Versioning Configuration](../configuration/versioning.md)
- [Localisation Configuration](../configuration/localisation/index.md)
