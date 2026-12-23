---
title: "Versionierung"
description: "Stelle mehrere Dokumentations-Releases gleichzeitig mit kontexttreuem Routenwechsel, Status-Tag-Badges sowie Banner- oder Layout-Überschreibungen pro Version bereit."
type: guide
---

Konfiguriere `versions` in `docmd.config.json`, um mehrere Dokumentations-Releases aus einem einzigen Build zu veröffentlichen. Das aktive Release wird direkt im Website-Root (`/`) erzeugt, ältere oder Vorab-Releases unter `/{id}/`, und beim Versionswechsel bleiben Lesende auf demselben Seitenpfad, sofern dieser existiert.

## Verzeichnisstruktur

::: filetree "Versionierte Docs"
my-project/
  docs/ # Aktives Release (current)
  docs-v1/ # Vorheriges Release
  **docmd.config.json**
:::

## Minimale Konfiguration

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

## Optionsreferenz

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `versions.current` | `string` | `id` des ersten Eintrags | Release, das für kanonisches SEO-Routing nach `/` kompiliert wird. |
| `versions.position` | `string` | `"sidebar-top"` | Platzierung des Umschalters (`"sidebar-top"`, `"sidebar-bottom"` oder `"header"` in Summer/Classic). |
| `versions.all` | `Version[]` | Erforderlich | Geordnete Liste der Release-Definitionen (Alias: `list`). |

### Felder eines Versionseintrags

| Feld | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Erforderlich | Kurze, URL-sichere Kennung (zum Beispiel `v2`, `11`, `beta`). |
| `dir` | `string` | `"docs-<id>"` | Quellordnerpfad für dieses Release. |
| `label` | `string` | Wie `id` | Anzeigename im Umschalter-Dropdown. |
| `tag` | `string \| object` | `undefined` | Status-Badge (`"beta"`, `"LTS"` oder `{ "text": "beta", "color": "blue" }`; Alias: `badge`). |
| `navigation` | `NavItem[]` | Lokale `navigation.json` | Optionale Überschreibung der Seitenleiste für diese Version. |
| `banners` / `layout` | `object` | Root-Standards | Optionales Ankündigungsbanner (z. B. ein Hinweis auf veraltete Docs) oder Layout-Überschreibung pro Version. |

## Wichtige Verhaltensweisen

- **Root-SEO-Route**: Die Version `current` wird unter `/` ausgeliefert, alle anderen Versionen unter `/{id}/`.
- **Kontexttreuer Routenwechsel**: Beim Wechsel von `/getting-started/` in `v2` zu `v1` springt der Browser direkt zu `/v1/getting-started/`, sofern die Seite dort vorhanden ist.
- **Auto-Compact bei benachbarten Umschaltern**: Wenn ein Versions-Dropdown mit `tag`-Badge dieselbe Zeile in `sidebar-top` mit dem Sprachumschalter teilt, faltet sich der Sprachumschalter bei knapper Breite automatisch auf das Übersetzungs-Icon zusammen.
- **Banner pro Version**: Hinterlege `banners.top` für ältere Versionen, um Lesende auf archivierte Dokumentation hinzuweisen und direkt zurück auf `/` zu verlinken.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Lokalisierung" url:"./localisation/index.md" icon:"languages" description:"Kombiniere Versionierung mit mehrsprachigem Routing (/{locale}/{version}/)." /:::
    :::
    ::: grid
        ::: tile "Site-Banner" url:"./site-banner.md" icon:"megaphone" description:"Zeige Hinweise auf veraltete Versionen in archivierten Releases an." /:::
    :::
:::
