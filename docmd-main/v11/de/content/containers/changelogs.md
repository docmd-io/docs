---
title: "Changelogs"
description: "Stelle strukturierte, zeitleistenbasierte Versionshistorien und Release-Protokolle mit automatischen Anker-Permalinks dar."
type: container
---

Der `changelog`-Container formatiert Versionshistorien als vertikale Zeitleiste mit Versions-Badges, automatischen `#changelog-<slug>`-Permalinks und voller Markdown-Unterstützung in jedem Release-Eintrag.

## Live-Vorschau

::: changelog
::: log "v2.0.0 (2026-03-15)"
**Major-Release**

Die Build-Pipeline bringt jetzt inkrementelles Caching und typisierte Plugin-Hooks mit.

- SPA-Router für sofortige Seitenübergänge hinzugefügt.
- Typisierte `definePlugin()`- und `defineTemplate()`-SDKs eingeführt.

::: callout tip "Build-Tempo"
Die Kalt-Kompilierungszeit ist in Multi-Projekt-Workspaces um 40 % gesunken.
:::
::: /log

::: log "v1.5.1 (2025-12-10)"
**Sicherheits-Patch**

- Bereinigung relativer URLs in Markdown-Attributen gehärtet.
- Parser-Abhängigkeiten aktualisiert.
::: /log

::: log "v1.0.0 (2024-05-01)"
Erste öffentliche Veröffentlichung.
::: /log
::: /changelog

## Syntax

```markdown
::: changelog
::: log "v2.0.0 (2026-03-15)"
Release-Details, Aufzählungen, Codeblöcke oder Callouts.
::: /log

::: log "v1.5.1 (2025-12-10)"
Zusammenfassung des Patches.
::: /log
::: /changelog
```

## Optionen und Attribute

| Element | Syntax | Beschreibung |
| :--- | :--- | :--- |
| Äußerer Container | `::: changelog` ... `::: /changelog` | Umschließt die gesamte Release-Zeitleiste. |
| Release-Eintrag | `::: log "Version (Datum)"` ... `::: /log` | Rendert ein Zeitleisten-Badge mit automatischem `#changelog-<slug>`-Permalink. |
| Ältere Trenn-Syntax | `== v1.0.0 (2024-05-01)` | Wird zur Abwärtskompatibilität mit älteren Docs weiterhin unterstützt. |

## Beispiele

### Ältere Trennzeichen-Syntax

```markdown
::: changelog
== v1.0.0 (2024-05-01)
Erste öffentliche Veröffentlichung.
::: /changelog
```

## Weiterführend

::: grids
    ::: grid
        ::: tile "Release Notes (v0.11.0)" url:"../../release-notes/0-11-0.md" icon:"package-check" description:"Lies die neuesten Release Notes zu docmd." /:::
    :::
    ::: grid
        ::: tile "Steps-Container" url:"./steps.md" icon:"list-ordered" description:"Erstelle nummerierte Schritt-für-Schritt-Anleitungen mit Anker-Permalinks." /:::
    :::
:::
