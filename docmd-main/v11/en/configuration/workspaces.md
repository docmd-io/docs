---
title: "Multi-Project Workspaces"
description: "Compile multiple independent documentation projects, libraries, and template demos into one unified site with shared assets and a project switcher."
type: guide
---

Workspaces compile multiple documentation projects from a single repository into one consolidated `site/` build under distinct URL prefixes (for example `/`, `/sdk/`, `/cli/`). Each project inherits root defaults and overrides only what it needs.

![Multi-project workspace architecture](/assets/images/blog/multi-repo-workspaces.webp){.size-large .align-centre}

## Directory setup

::: filetree "Workspace repository"
my-docs/
  assets/ # Shared logos, CSS, and images inherited by all projects
  main-docs/
    docmd.config.json # Project-level overrides
    index.md
  sdk-docs/
    docmd.config.json
    index.md
  **docmd.config.json** # Root workspace manifest
  package.json
:::

## Workspace configuration

Declare projects under top-level `workspace` in your root `docmd.config.json`. Any root key (`template`, `theme`, `cloud`, `layout.banners`, `plugins`) acts as a fallback default for every project:

```json "docmd.config.json"
{
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "prefix": "/", "src": "main-docs", "title": "Docs", "tag": "v0.11" }
      ],
      "Libraries": [
        { "prefix": "/sdk", "src": "sdk-docs", "title": "SDK Reference" }
      ],
      "Demos": [
        { "prefix": "/demo-dark", "src": "demos/dark", "title": "Dark Demo", "hidden": true }
      ]
    }
  },
  "template": "default",
  "theme": { "appearance": "system", "palette": "default" }
}
```

### Workspace options

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `workspace.projects` | `object \| array` | Required | Grouped map (`{ "Group": [...] }`), flat array, or `[{ group, items }]`. Exactly one project must have `prefix: "/"`. |
| `workspace.assets` | `string` | `"assets"` | Shared assets folder inherited by every project. |
| `workspace.switcher.enabled` | `boolean` | `true` | Shows the Project Switcher dropdown when two or more projects exist. |
| `workspace.switcher.position` | `string` | `"sidebar-top"` | Placement: `"sidebar-top"`, `"sidebar-bottom"`, `"options-menu"`, or `"header"`. |
| `workspace.switcher.showPath` | `boolean` | `false` | Displays URL route prefixes beside project titles in the switcher dropdown (alias `showPrefix`). Defaults to clean titles only. |

### Project entry fields

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `prefix` | `string` | Yes | Unique URL route prefix (`"/"` for the root project). |
| `src` | `string` | Yes | Relative folder containing project content and optional `docmd.config.json`. |
| `title` | `string` | No | Display title shown in the Project Switcher. |
| `icon` | `string` | No | Optional Lucide icon name. |
| `tag` | `string \| object` | No | Status badge (for example `"beta"` or `{ "text": "New", "color": "green" }`; alias `badge`). |
| `hidden` | `boolean` | No | Compiles the project normally without listing it in the switcher unless currently active. |

## Configuration cascade

Settings resolve in three layers from lowest to highest priority:

1. **Root workspace `docmd.config.json`**: global defaults across all projects.
2. **Sub-project `docmd.config.json`**: overrides root settings for that project.
3. **Sub-project `navigation.json`**: always takes precedence for that project's sidebar.

## Shared assets and build workflow

Shared files in root `assets/` are copied into every build; a sub-project's local `assets/` file with the same relative path overrides the shared file.

::: code-group
```bash [Development]
npx @docmd/core dev
```
```bash [Production build]
npx @docmd/core build
```
:::

During `dev`, editing a file triggers a targeted rebuild of only the affected project. During `build`, all projects merge into the root `out` directory (`site/`).

## Constraints

- Exactly one project must declare `prefix: "/"`.
- Every project must have a unique `prefix`.
- Configure `out` only in the root `docmd.config.json`, not in sub-project configs.

## Related

::: grids
    ::: grid
        ::: tile "Versioning" url:"./versioning.md" icon:"git-branch" description:"Combine multi-version docs inside any workspace project." /:::
    :::
    ::: grid
        ::: tile "Workspaces & i18n Blog Guide" url:"../blog/multi-repo-workspaces.md" icon:"newspaper" description:"See how docs.docmd.io combines workspaces, versions, and 4 locales." /:::
    :::
:::
