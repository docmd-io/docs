---
title: "Plugins verwenden"
description: "Installiere, konfiguriere, deaktiviere und begrenze die 12 integrierten Plugins, 4 optionalen offiziellen Plugins sowie Pakete von Drittanbietern in docmd."
type: concept
---

`docmd` liefert 12 Kern-Plugins direkt mit `@docmd/core` aus und bietet 4 optionale offizielle Plugins, die bei Bedarf installiert werden. Pakete von Drittanbietern fügst du über deinen Paketmanager hinzu, oder du entwickelst mit dem [Plugin-SDK](../api/plugins.md) eigene Plugins.

![Illustration zum Plugin-Ökosystem](/assets/images/docs/plugins-ecosystem.webp){.size-large .align-centre}

## Plugins über die CLI verwalten

```bash
# Offizielles Plugin installieren und in docmd.config.json registrieren
npx @docmd/core add iconify

# Plugin entfernen und docmd.config.json bereinigen
npx @docmd/core remove iconify
```

Mit `-V` (`--verbose`) zeigst du die vollständigen Paketmanager-Logs an. Wenn du einen offiziellen Plugin-Schlüssel direkt in `docmd.config.json` einträgst, bevor das Paket installiert ist, installiert `docmd` beim nächsten Build automatisch die passende `@docmd/plugin-*`-Version.

## Integrierte Kern-Plugins

Diese 12 Plugins sind direkt in `@docmd/core` enthalten. Elf davon laufen automatisch (du kannst jedes einzeln mit `false` oder `{ "enabled": false }` deaktivieren); **`ai` ist Opt-in** und erzeugt keinerlei Client-Assets, solange du nicht auf oberster Ebene `cloud` oder `plugins.ai` konfigurierst:

| Plugin | Schlüssel | Standard | Zweck |
| :--- | :--- | :---: | :--- |
| [Suche](./search.md) | `search` | Aktiviert | Offline-Volltextsuche mit MiniSearch und optionale semantische Int8-Vektoren |
| [SEO](./seo.md) | `seo` | Aktiviert | Meta-Tags, OpenGraph, Twitter-Cards, JSON-LD, `robots.txt`, KI-Bot-Regeln |
| [Sitemap](./sitemap.md) | `sitemap` | Aktiviert | Erzeugt `sitemap.xml` (erfordert `url` in der Konfiguration) |
| [Analytics](./analytics.md) | `analytics` | Aktiviert (inaktiv bis konfiguriert) | 9 Analytics-Anbieter sowie einheitliches automatisches Event-Tracking |
| [LLMs](./llms.md) | `llms` | Aktiviert | Erzeugt `llms.txt`, `llms-full.txt` und `llms.json` |
| [OKF-Bundle](./okf.md) | `okf` | Aktiviert | Erzeugt Open-Knowledge-Format-Manifeste und optionalen Konzeptgraphen |
| [Mermaid](./mermaid.md) | `mermaid` | Aktiviert (bedingt) | Rendert Mermaid-Diagramme mit bedingtem ESM-Chunk-Laden |
| [Git-Integration](./git.md) | `git` | Aktiviert (bei Git-Repo) | Zeitstempel der letzten Aktualisierung, Commit-Verlauf und Bearbeitungslinks |
| [OpenAPI](./openapi.md) | `openapi` | Aktiviert (bedingt) | Statische OpenAPI-3.x-Dokumentation mit interaktiver Mock-/Live-API-Konsole |
| [Playground](./playground.md) | `playground` | Aktiviert (bedingt) | Interaktive JS-, HTML- und CSS-Sandbox |
| [MDX](../content/mdx.md) | `mdx` | Aktiviert | JSX-Komponenten zur Build-Zeit und abgeschottete Ausdrücke über `lite-mdx` |
| [KI-Assistent](./ai.md) | `ai` | **Opt-in** | Faktenbasierter RAG-Assistent über [Cloud Relay](../configuration/cloud.md) oder selbst gehostetes BYOK |

## Optionale offizielle Plugins

Installiere optionale Plugins mit `npx @docmd/core add <name>` oder trage sie zur automatischen Installation unter `plugins` ein:

| Plugin | Installationsbefehl | Laufzeit | Zweck |
| :--- | :--- | :--- | :--- |
| [Iconify](./iconify.md) | `npx @docmd/core add iconify` | Statisch | Über 200.000 Vektor-Icons zur Build-Zeit eingebettet und lokal zwischengespeichert |
| [Mathematik (KaTeX)](./math.md) | `npx @docmd/core add math` | Statisch | LaTeX-/KaTeX-Gleichungen zur Build-Zeit mit bedingtem CSS-Laden |
| [PWA-Unterstützung](./pwa.md) | `npx @docmd/core add pwa` | Statisch | `manifest.webmanifest` und Offline-Caching per Service Worker |
| [Threads](./threads.md) | `npx @docmd/core add threads` | Live-Server (`docmd serve`) | Inline-Review-Diskussionen direkt auf Markdown-Basis und Git-Synchronisierung |

## Plugins von Drittanbietern

Installiere Community- oder interne Plugins über deinen Paketmanager und registriere sie mit dem vollständigen Paketnamen (oder einem relativen Pfad innerhalb deines Projektverzeichnisses):

```json "docmd.config.json"
{
  "plugins": {
    "my-custom-plugin": {
      "enabled": true
    }
  }
}
```

## Eingrenzung pro Seite und für Blank-Layouts

Überschreibe Plugins global auf `layout: blank`-Seiten oder pro Datei im YAML-Frontmatter:

```yaml
---
title: "Eigenständige Seite"
layout: blank
plugins:
  math: true
  threads: false
---
```

## Isolierung und Sicherheitsgarantien

Jeder Plugin-Deskriptor wird beim Start validiert, Hook-Aufrufe sind gegen Fehler isoliert, sodass ein einzelnes Plugin niemals den gesamten Build abstürzen lassen kann, und Plugins dürfen nur die Fähigkeiten ausführen, die in ihrem Deskriptor deklariert sind.

## Weiterführend

::: grids
    ::: grid
        ::: tile "Plugin-SDK" url:"../api/plugins.md" icon:"code-2" description:"Typisierte Plugins mit definePlugin(), Lifecycle-Hooks und RPC-Aktionen schreiben." /:::
    :::
    ::: grid
        ::: tile "Cloud Relay" url:"../configuration/cloud.md" icon:"cloud" description:"Den optionalen KI-Assistenten ganz ohne Backend-Infrastruktur aktivieren." /:::
    :::
:::
