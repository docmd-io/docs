---
title: "Verlinkung & Referenzen"
description: "Schreibe relative Markdown-Links mit automatischer URL-Normalisierung, Abschnittsankern, externen Links für neue Tabs und unverarbeiteten raw-Asset-Links."
type: reference
---

`docmd` normalisiert interne Markdown-Links automatisch zur Build-Zeit. Verlinke direkt auf `.md`-Quelldateien über relative Pfade, damit Links sowohl in deinem Editor als auch auf der kompilierten Website funktionieren.

## Regeln zur URL-Normalisierung

Der Compiler schreibt relative Ziele in Markdown-Texten, Buttons, Tags und `navigation.json` in kanonische Verzeichnisrouten um:

| Eingabepfad | Kompilierte URL | Regel |
| :--- | :--- | :--- |
| `overview.md` | `overview/` | Entfernt `.md` und hängt `/` an |
| `overview` | `overview/` | Hängt ein abschließendes `/` an |
| `overview/` | `overview/` | Behält den kanonischen Verzeichnispfad bei |
| `release-1.0.md` | `release-1.0/` | Behält Punkte im Dateinamen bei |
| `localisation/index.md` | `localisation/` | Entfernt `index`, um auf den Ordnerstamm aufzulösen |
| `../index.md` | `../` | Löst auf das übergeordnete Verzeichnis auf |
| `overview.md#settings` | `overview/#settings` | Behält Hash-Fragmente bei |
| `api.md?tab=curl` | `api/?tab=curl` | Behält Query-Parameter bei |
| `https://example.com` | `https://example.com` | Lässt externe URLs unverändert |

## Interne Dokument-Links

Schreibe relative Dateisystempfade ausgehend von der aktuellen Datei:

| Ziel | Syntax-Beispiel |
| :--- | :--- |
| Seite im selben Ordner | `[Codeblöcke](./code.md)` |
| Seite im Unterverzeichnis | `[API-Referenz](../../layouts/reference.md)` |
| Verzeichnis-Index | `[Lokalisierung](../../configuration/localisation/index.md)` |
| Übergeordnetes Verzeichnis | `[Frontmatter](../frontmatter.md)` |
| Seite mit Query-String | `[Installation](../../getting-started/installation.md?tab=pnpm)` |

## Abschnittsanker-Links

Verweise mit `#`-Fragmenten gezielt auf Überschriften derselben oder einer anderen Seite:

```markdown
[Zu Protokollen springen](#protocols-and-asset-paths)
[CLI-Flags](../../reference/cli-commands.md#global-options)
```

::: callout tip "Verschachtelte vs. GitHub-Überschriften-IDs" icon:hash
Standardmäßig (`markdown.headingIds: "nested"`) schließen Überschriftenanker übergeordnete Überschriften mit ein, um Kollisionen zu vermeiden (zum Beispiel `#setup-configuration`). Setze `"markdown": { "headingIds": "github" }` in `docmd.config.json` oder `headingIds: github` im Frontmatter für flache, GitHub-kompatible Slugs.
:::

## Externe Links in neuem Tab

Stelle einer URL `external:` voran, um `target="_blank" rel="noopener noreferrer"` auszugeben. Das Präfix `external:` wird aus dem fertigen `href` entfernt:

```markdown
[GitHub-Repository](external:https://github.com/docmd-io/docmd)
[Anleitung im neuen Tab öffnen](external:../../configuration/index.md)
```

## Unverarbeitete Raw-Asset-Links

Stelle einem Ziel `raw:` voran, um die URL-Normalisierung zu umgehen, wenn du direkt auf eine herunterladbare Quell- oder Manifestdatei verlinkst:

```markdown
[Schema herunterladen](raw:schema/docmd.schema.json)
```

## Links in Containern und Navigation

Inline-Container (`::: button`, `::: tag`, `::: icon`) akzeptieren dieselben relativen Pfade sowie die Präfixe `external:` und `raw:`:

```markdown
::: button "Schnellstart" url:"../../getting-started/quick-start.md" icon:"rocket" /:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"github" /:::
::: tag "v0.11.0" url:"../../release-notes/0-11-0.md" color:"success" /:::
```

Setze in `navigation.json` `"external": true` bei Einträgen, die sich in einem neuen Tab öffnen sollen:

```json "navigation.json"
[
  { "title": "Konfiguration", "path": "/configuration/" },
  { "title": "GitHub", "path": "https://github.com/docmd-io/docmd", "external": true }
]
```

## Protokolle und Asset-Pfade

Standardprotokolle und statische Root-Pfade werden unverändert durchgereicht:

- **HTTPS-Links**: `[docmd-Startseite](https://docmd.io)` öffnet im aktuellen Tab, sofern kein `external:` vorangestellt ist.
- **E-Mail-Links**: `[Support](mailto:help@docmd.io)` öffnet das E-Mail-Programm der Lesenden.
- **Statische Assets**: `[Archiv herunterladen](/assets/release.zip)` umgeht die Umschreibung von Markdown-Routen.

::: callout tip "Aussagekräftige Linktexte" icon:sparkles
Formuliere sprechende Linktexte (`[PWA-Caching konfigurieren](../../plugins/pwa.md)`) statt generischer Phrasen wie „hier klicken“. Sprechende Anker erleichtern die Navigation per Screenreader und liefern KI-Agenten klare Verknüpfungen in `llms.txt` und OKF-Bundles.
:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "Buttons-Container" url:"../containers/buttons.md" icon:"mouse-pointer-click" description:"Gestalte interne und externe Links als auffällige Aktions-Buttons." /:::
    :::
    ::: grid
        ::: tile "Doctor & Link-Prüfung" url:"../../reference/doctor.md" icon:"shield-check" description:"Erkenne defekte interne Links und ungültige Asset-Verweise vor dem Deployment." /:::
    :::
:::
