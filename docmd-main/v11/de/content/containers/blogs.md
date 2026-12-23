---
title: "Blogs & Artikel"
description: "Bette dynamische, filterbare und paginierte Artikel-Raster sowie redaktionelle Listen überall mit ::: blogs ein."
---

Der Container `::: blogs` (Alias: `::: articles`) fragt zur Build-Zeit Artikel deiner Website ab und rendert sie als responsives Vorschaukachel-Raster oder als klare redaktionelle Liste, komplett mit interaktiver clientseitiger Tag-Filterung und Paginierung.

## Schnelle Verwendung

```markdown
::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## Live-Vorschau als Raster

Hier siehst du einen aktiven `::: blogs`-Container, der direkt die `/blog/`-Artikel dieser Dokumentationsseite lädt:

::: blogs view:grid limit:4 cols:2 filter:true /:::

## Live-Vorschau als Liste

Wechsle zu `view:list` für kompakte Changelog-artige oder redaktionelle Listen, optional auf bestimmte Tags eingegrenzt:

```markdown
::: blogs view:list limit:3 tags:"KI" filter:false /:::
```

::: blogs view:list limit:3 tags:"KI" filter:false /:::

## Konfigurationsoptionen

| Attribut | Werte | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `view` | `grid` \| `list` | `grid` | Rendert Vorschaukarten (`grid`) oder klare redaktionelle Zeilen (`list`). |
| `cols` | `2` \| `3` | `2` | Anzahl der Spalten im `grid`-Modus (auf kleineren Bildschirmen responsiv). |
| `limit` | `number` | `6` | Artikel pro Seite (`0` deaktiviert die Paginierung und zeigt alle an). |
| `filter` | `true` \| `false` | `true` | Zeigt interaktive Tag-Filter-Chips oberhalb der Sammlung an, sobald 2 oder mehr Tags vorhanden sind. |
| `tags` | `"KI,Release"` | *(alle)* | Filtert die Sammlung vorab auf Artikel, die mindestens einen der genannten Tags tragen. |
| `dir` | `"/blog"` | *(alle)* | Beschränkt passende Artikel auf ein bestimmtes Verzeichnispräfix. |
| `sort` | `newest` \| `oldest` \| `title` | `newest` | Steuert die Sortierreihenfolge anhand von `date` oder `title` im Frontmatter. |
| `show` | `"image,date,author,tags,excerpt,readingTime"` | *(alle)* | Legt explizit fest, welche Metadatenfelder auf Karten erscheinen. |
| `hide` | `"image,author"` | *(keine)* | Blendet einzelne Felder aus, ohne die gesamte `show`-Liste neu schreiben zu müssen. |
| `featured` | `true` \| `false` | `false` | Zeigt nur Artikel mit `featured: true` im Frontmatter an. |
| `empty` | `"Noch keine Beiträge."` | *(Standard)* | Eigener Fallback-Text, wenn keine Artikel passen. |

::: callout tip "Welche Seiten werden eingesammelt?" icon:sparkles
`::: blogs` sammelt automatisch jede veröffentlichte Seite (keinen Entwurf) mit `layout: article` (oder `layout: blog`) sowie Seiten in `/blog/` oder `/articles/`. Setze `draft: true` oder `listed: false` im Frontmatter, um eine Seite auszuschließen.
:::
