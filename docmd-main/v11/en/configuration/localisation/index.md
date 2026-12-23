---
title: "Localisation"
description: "Serve multi-language documentation with locale-first routing, graceful default-locale fallbacks, auto-compact switchers, and string mode."
type: guide
---

Configure `i18n` in `docmd.config.json` to publish documentation in multiple languages. `docmd` serves the default locale at `/`, prefixes additional locales under `/{id}/`, translates system UI strings, and falls back to the default locale automatically whenever a page has not been translated yet.

## Minimal configuration

```json "docmd.config.json"
{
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

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `default` | `string` | First locale | Locale ID served at `/`. Non-default locales serve at `/{id}/`. |
| `locales` | `Locale[]` | Required | Array of locale definitions (`id`, `label`, `dir`, `tag`, `translations`, `banners`, `layout`). |
| `position` | `string` | `"options-menu"` | Switcher placement: `"options-menu"`, `"sidebar-top"`, or `"sidebar-bottom"`. |
| `stringMode` | `boolean` | `false` | Translates `layout: blank` custom HTML pages via `data-i18n` attributes and JSON maps. |
| `inPlace` | `boolean` | `false` | Swaps `data-i18n` strings client-side without URL navigation (for custom SPAs/portals). |

### Locale entry fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Required | Folder name and URL prefix (for example `en`, `de`, `fr-ca`). |
| `label` | `string` | Same as `id` | Display name shown in the language switcher. |
| `dir` | `"ltr" \| "rtl"` | Auto | Text direction (auto-detects `rtl` for `ar`, `he`, `fa`, `ur`, `dv`, `ps`, `yi`). |
| `tag` | `string \| object` | `undefined` | Optional status badge (for example `"beta"` or `{ "text": "WIP", "color": "amber" }`). |
| `translations` | `object` | `{}` | Custom UI string overrides (see [UI Strings & SEO](./ui-strings.md)). |

## URL structure and versioning

When paired with [Versioning](../versioning.md), locale prefixes come first (`/{locale}/{version}/page`):

```text
/                       # Default locale, current version
/getting-started/       # Default locale page
/10/                    # Default locale, older version
/de/                    # German locale, current version
/de/10/                 # German locale, older version
```

Switching languages preserves the active page and version automatically.

## Missing locales and fallbacks

If a declared locale directory does not exist on disk, `docmd` keeps it visible in the dropdown with a disabled state so readers never hit a 404. If a specific page is missing in a non-default locale, `docmd` falls back cleanly to the default-locale version with a localised notice.

## Language switcher placement and auto-compact mode

| Position | Behaviour |
| :--- | :--- |
| `options-menu` *(default)* | Compact translate icon (`文A`) alongside Search and Theme controls. |
| `sidebar-top` | Dropdown at the top of the sidebar beside Version and Project switchers. |
| `sidebar-bottom` | Dropdown pinned to the bottom of the sidebar. |

When `sidebar-top` hosts both a version switcher (with a `tag` badge) and a language switcher on the same row, `docmd` automatically compacts the language switcher to its translate icon whenever horizontal space gets tight, expanding the full list on click.

## String mode for blank HTML pages

Directory mode (separate `en/`, `de/`, `zh/` Markdown folders) is the default for documentation prose. For bespoke `layout: blank` pages written in raw HTML, enable `"stringMode": true` to translate tagged elements via `data-i18n` attributes and `assets/i18n/{locale}.json` dictionaries.

See [String replacement i18n in Blank Pages](../../layouts/blank.md#string-replacement-i18n-for-custom-html) for full `data-i18n` syntax and client API details.

## Related

::: grids
    ::: grid
        ::: tile "Translated Content" url:"./translated-content.md" icon:"languages" description:"Folder layout, per-file fallbacks, and translated sidebar navigation." /:::
    :::
    ::: grid
        ::: tile "UI Strings & SEO" url:"./ui-strings.md" icon:"globe" description:"Override built-in UI strings and automatic hreflang tags." /:::
    :::
    ::: grid
        ::: tile "Blank (No-Style) Pages" url:"../../layouts/blank.md" icon:"file-code" description:"Use data-i18n string replacement on custom HTML landing pages." /:::
    :::
:::
