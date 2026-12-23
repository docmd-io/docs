---
title: "Warum KI-Agenten einen Wissensgraphen brauchen und nicht nur eine Sitemap"
description: "Wie du typisierte Konzepte, aussagekräftige Metadaten und Querverweise strukturierst, damit sich dein Open Knowledge Format (OKF)-Bundle und llms.txt optimal ergänzen."
layout: article
date: "2026-12-12"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["KI", "OKF"]
cover: "/assets/images/blog/okf-knowledge-bundles.webp"
backLabel: "Zurück zum Blog"
---

[`@docmd/plugin-okf`](../plugins/okf.md) erstellt bei jedem Build automatisch ein [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)-Bundle (OKF). Während [`llms.txt`](../plugins/llms.md) einem KI-Modell eine flache Seitenliste liefert, strukturiert OKF deine Website als typisierten Wiki-Graphen, durch den Agenten gezielt navigieren können.

## Ein Wiki-Graph statt eines Ordnerbaums

Menschliche Lesende durchstöbern Dokumentation meist von oben nach unten über eine Seitenleiste. Coding-Agenten bewegen sich dagegen horizontal: Sie springen von einem API-Endpunkt zu dessen Authentifizierungsmodell, Fehlercodes und Deployment-Vorgaben.

OKF hält diesen Vertrag bewusst minimal:

1. **Ein Pflichtfeld**: Jedes Konzept deklariert einen `type` (`api`, `guide`, `reference`, `runbook`, `concept`).
2. **Unabhängigkeit von Erzeuger und Konsument**: Jedes Build-Tool kann OKF ausgeben, und jeder Agent, jede Suchmaschine und jeder Visualisierer kann es lesen.
3. **Format statt Plattform**: Reine YAML- und Markdown-Dateien in `site/okf/`, frei von proprietären Diensten.

## Aufbau eines generierten Bundles

::: filetree "site/okf/"
okf/
  **okf.yaml** # Typisiertes Konzept-Manifest mit Tags, Pfaden und Beschreibungen
  index.md # Nach Konzepttyp gruppierter Katalog
  concepts/
    api-authentication.md
    multi-project-workspaces.md
  graph/ # Wird erzeugt, wenn plugins.okf.graph auf true steht
    index.html
    graph.json
  _meta/
    bundle.json
    lint-report.txt
:::

## Aussagekräftige Konzepttypen vergeben

`@docmd/plugin-okf` leitet `type` automatisch aus URL-Präfixen ab (`/api/` -> `api`, `/reference/` -> `reference`, `/guides/` -> `guide`), und du kannst den Typ im Frontmatter explizit überschreiben:

```yaml
---
type: api
title: "Authentication API"
description: "OAuth 2.0 and JWT token verification flow for the Projects API."
tags: ["auth", "security"]
---
```

Wenn jede Seite einen klaren `type` und eine verständliche `description` trägt, erkennt ein Agent beim Scannen von `okf.yaml` sofort, welche Datei eine ausführbare API-Spezifikation enthält und welche einen konzeptionellen Überblick bietet.

## Querverweise formen den Graphen

Beziehungen in `graph.json` entstehen direkt aus deinen internen Markdown-Links. Verlinke vorwärts, wenn du eine Abhängigkeit einführst (zum Beispiel [MCP & Agent Skills](./mcp-and-agent-skills.md)), und zurück von begleitenden Leitfäden (wie [KI-Assistenten hinzufügen](./ai-assistant-setup.md)). Vermeide es, jedes wiederkehrende Substantiv zu verlinken; sinnvolle Kanten halten den Graphen präzise.

## Wann sich OKF neben flachem KI-Kontext lohnt

- **Flacher Kontext (`llms.txt`)**: Ideal, wenn ein Agent auf Sites mit unter ~50 Seiten alles auf einmal braucht.
- **Typisierter Graph (`okf/okf.yaml`)**: Ideal auf größeren Sites, bei denen das Laden aller Seiten Kontext-Tokens verschwendet; der Agent liest zuerst das Manifest und ruft nur die benötigten Konzepte ab.

Um eine einzelne Seite aus OKF auszuschließen, sie aber in der Suche zu behalten, setze `okf: false` im Frontmatter. Mit `noindex: true` schließt du eine Seite aus allen nachgelagerten Ausgaben aus (Suche, Sitemap, `llms.txt` und OKF).

## Vier Fehler, die du vermeiden solltest

### Explizite Konzepttypen weglassen

Wenn 80 % deines Manifests standardmäßig auf `concept` stehen, können Agenten Leitfäden nicht von API-Referenzen unterscheiden. Pflege `type` im Frontmatter konsequent in allen Bereichen.

### Verwaiste Seiten ohne eingehende Links stehen lassen

Eine unverlinkte Seite erscheint in `graph.json` als isolierter Knoten. Verweise mindestens aus einer übergeordneten Übersicht oder einem Abschnitt **Weiterführend** auf sie.

### Kryptische Beschreibungen formulieren

Schreibe verständliche Beschreibungen (*„Wöchentlich aktive Nutzer, berechnet aus dem Event-Stream“*) statt interner Abkürzungen (*„WAU (ms)“*).

### Den Lint-Bericht ignorieren

Prüfe nach `docmd build` die Datei `site/okf/_meta/lint-report.txt`, um untypisierte Konzepte, defekte Links und isolierte Knoten vor dem Release aufzuspüren.

## Weiterführend

- [Referenz zum OKF-Bundle-Plugin](../plugins/okf.md)
- [Referenz zum LLMs-Plugin](../plugins/llms.md)
- [KI-Assistent mit Cloud Relay einrichten](./ai-assistant-setup.md)
