---
title: "Changelogs"
description: "Render structured, timeline-based version histories and release logs with automatic anchor permalinks."
type: container
---

The `changelog` container formats version histories as a vertical timeline with version badges, automatic `#changelog-<slug>` permalinks, and full Markdown support inside each release entry.

## Live preview

::: changelog
::: log "v2.0.0 (2026-03-15)"
**Major release**

The build pipeline now ships incremental caching and typed plugin hooks.

- Added SPA router for instant page transitions.
- Introduced typed `definePlugin()` and `defineTemplate()` SDKs.

::: callout tip "Build speed"
Cold compilation time dropped by 40% across multi-project workspaces.
:::
::: /log

::: log "v1.5.1 (2025-12-10)"
**Security patch**

- Hardened relative URL sanitisation in Markdown attributes.
- Updated parser dependencies.
::: /log

::: log "v1.0.0 (2024-05-01)"
Initial public release.
::: /log
::: /changelog

## Syntax

```markdown
::: changelog
::: log "v2.0.0 (2026-03-15)"
Release details, bullet lists, code blocks, or callouts.
::: /log

::: log "v1.5.1 (2025-12-10)"
Patch summary.
::: /log
::: /changelog
```

## Options and attributes

| Element | Syntax | Description |
| :--- | :--- | :--- |
| Outer container | `::: changelog` ... `::: /changelog` | Wraps the complete release timeline. |
| Release entry | `::: log "Version (Date)"` ... `::: /log` | Renders a timeline badge with an automatic `#changelog-<slug>` permalink. |
| Legacy entry marker | `== v1.0.0 (2024-05-01)` | Supported for backwards compatibility with older docs. |

## Examples

### Legacy separator syntax

```markdown
::: changelog
== v1.0.0 (2024-05-01)
Initial public release.
::: /changelog
```

## Related

::: grids
    ::: grid
        ::: tile "Release Notes (v0.11.0)" url:"../../release-notes/0-11-0.md" icon:"package-check" description:"Read the latest docmd release notes." /:::
    :::
    ::: grid
        ::: tile "Steps Container" url:"./steps.md" icon:"list-ordered" description:"Build numbered sequential guides with anchor permalinks." /:::
    :::
:::
