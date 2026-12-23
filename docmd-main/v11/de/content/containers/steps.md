---
title: "Schritte"
description: "Verwandle nummerierte Schritte und geordnete Listen in übersichtliche visuelle Timelines und Tutorials in docmd."
---

Der Container `steps` verwandelt aufeinanderfolgende Anweisungen in nummerierte vertikale Timelines mit Permalinks beim Hovern. Er eignet sich ideal für technische Tutorials und schrittweise Anleitungen.

## Container-Syntax

```markdown
::: steps # Äußerer Wrapper für die zeitliche Abfolge
::: step [title:"Schritt-Überschrift"] # Öffnet einen einzelnen Schritt
Inhalt von Schritt 1 (Markdown-Text, Codeblöcke, Callouts, Bilder)...
::: /step # Expliziter Abschluss des Schritts

::: step [title:"Überschrift Schritt 2"] # Öffnet den zweiten Schritt
Inhalt von Schritt 2...
::: /step
::: /steps # Expliziter Abschluss der Timeline
```

## Funktionen & unterstützte Attribute

| Parameter / Element | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Schritt-Titel** | `"String"` \| `title:"..."` | Überschrift am oberen Rand jedes Timeline-Knotens (1. Positionsargument oder `title:"..."`). |
| **Timeline-Knoten** | Automatisch | Jeder `::: step`-Block zählt die Schrittnummer automatisch hoch (1, 2, 3...). |
| **Untercontainer** | `::: step` ... `::: /step` | Explizite Schritt-Wrapper. Die ältere Syntax mit nummerierten Listen (`1.`, `2.`) wird weiterhin vollständig unterstützt. |
| **Schließende Tags** | `::: /steps`, `::: /step`, `:::` | Unterstützt explizit benannte schließende Tags oder generische `:::`-Abschlüsse. |


## Anwendungsbeispiele

### Grundlegender Ablauf

Eine klare Abfolge für das Onboarding mit expliziten `::: step`-Containern:

```markdown
::: steps # Onboarding-Ablauf
::: step "Projekt initialisieren" # Schritt 1
Führe `npx @docmd/core init` aus, um deine Verzeichnisstruktur anzulegen.
::: /step

::: step "Inhalte schreiben" # Schritt 2
Schreibe deine Dokumentation in gewöhnlichen Markdown-Dateien.
::: /step

::: step "Bauen & veröffentlichen" # Schritt 3
Führe `npx @docmd/core build` aus, um die statische Produktionsausgabe zu erstellen.
::: /step
::: /steps
```

::: steps # Onboarding-Ablauf
::: step "Projekt initialisieren" # Schritt 1
Führe `npx @docmd/core init` aus, um deine Verzeichnisstruktur anzulegen.
::: /step

::: step "Inhalte schreiben" # Schritt 2
Schreibe deine Dokumentation in gewöhnlichen Markdown-Dateien.
::: /step

::: step "Bauen & veröffentlichen" # Schritt 3
Führe `npx @docmd/core build` aus, um die statische Produktionsausgabe zu erstellen.
::: /step
::: /steps

### Schritte mit eingebetteten Inhalten

Schritte unterstützen eingebettete Codeblöcke, Callout-Hinweise und verschachtelte Container:

````markdown
::: steps # Erweiterte Deployment-Anleitung
::: step "Umgebung konfigurieren"
Lege deine Projektoptionen in `docmd.config.json` fest.

::: callout info title:"IDE-Tipp"
Nutze `defineConfig`, um in deiner IDE Autovervollständigung für die Konfigurationsschlüssel zu aktivieren.
:::
::: /step

::: step "Produktions-Build erzeugen"
Führe den Build-Befehl aus, um eine optimierte statische Website zu generieren.

```bash
npx @docmd/core build
```
::: /step

::: step "In der Infrastruktur bereitstellen"
Veröffentliche das kompilierte Verzeichnis `site/` auf S3, Cloudflare Pages oder Vercel.
::: /step
::: /steps
````

::: steps # Erweiterte Deployment-Anleitung
::: step "Umgebung konfigurieren"
Lege deine Projektoptionen in `docmd.config.json` fest.

::: callout info "IDE-Tipp"
Nutze `defineConfig`, um in deiner IDE Autovervollständigung für die Konfigurationsschlüssel zu aktivieren.
:::
::: /step

::: step "Produktions-Build erzeugen"
Führe den Build-Befehl aus, um eine optimierte statische Website zu generieren.

```bash
npx @docmd/core build
```
::: /step

::: step "In der Infrastruktur bereitstellen"
Veröffentliche das kompilierte Verzeichnis `site/` auf S3, Cloudflare Pages oder Vercel.
::: /step
::: /steps

## Ältere Syntax mit nummerierten Listen

Bestehende Dokumentationen mit nummerierten `1.`-Listen innerhalb von `::: steps` werden weiterhin unverändert geparst:

```markdown
::: steps
1.  **Umgebung konfigurieren**
    Lege die Optionen in `docmd.config.json` fest.
::: /steps
```
