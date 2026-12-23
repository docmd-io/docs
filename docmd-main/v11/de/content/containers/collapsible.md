---
title: "Klappbare Abschnitte"
description: "Bette interaktive Akkordeon-Elemente für FAQs, technische Details und optionale Inhalte in docmd ein."
---

Der Container `collapsible` erzeugt ein interaktives, auf- und zuklappbares HTML-`<details>`-Akkordeon. Er eignet sich ideal für FAQs und umfangreiche Konfigurationsoptionen, da weiterführende Details jederzeit erreichbar bleiben, ohne die Hauptansicht deiner Dokumentation zu überladen.

## Container-Syntax

```markdown
::: collapsible [open] [title:"Zusammenfassungstext"] [icon:icon_name] # Öffnet den klappbaren Abschnitt
Interaktiver Inhalt (Markdown-Text, Codeblöcke, Listen, Callouts)...
::: /collapsible # Expliziter schließender Tag
```

## Funktionen & unterstützte Attribute

| Parameter / Eigenschaft | Typ | Beschreibung |
| :--- | :--- | :--- |
| **Aufklapp-Flag** | `open` | Optional. Zeigt das Akkordeon beim ersten Laden der Seite bereits aufgeklappt an. |
| **Zusammenfassungstitel** | `"String"` \| `title:"..."` | Überschrift auf der klappbaren Leiste (1. Positionsargument oder `title:"..."`). |
| **Icons** | `icon:NAME` | Optional. Fügt ein [Lucide](external:https://lucide.dev/icons)-Icon vor dem Titel ein. |
| **Aliase** | `::: accordion`, `::: details` | `::: accordion`, `::: details` sowie die Variante ohne Leerzeichen `:::collapsible` werden nativ unterstützt. |
| **Gruppierung** | `::: accordion-group [exclusive]` | Verbindet gestapelte Akkordeons zu einer gemeinsamen Karte mit Trennlinien; mit `exclusive` schließen sich Geschwisterelemente automatisch, sobald eines geöffnet wird. |
| **Schließende Tags** | `::: /collapsible`, `::: /accordion`, `::: /details`, `:::` | Unterstützt explizit benannte schließende Tags oder generische `:::`-Abschlüsse. |


## Anwendungsbeispiele

### Standardmäßig zugeklappt

Ein klappbarer Abschnitt ist standardmäßig geschlossen und sorgt so für eine ruhige Ausgangsansicht:

```markdown
::: collapsible title:"Wie aktualisiere ich @docmd/core?"
Führe `npm update -g @docmd/core` aus, um die neueste stabile Version der Engine zu installieren.
::: /collapsible
```

::: collapsible "Wie aktualisiere ich @docmd/core?"
Führe `npm update -g @docmd/core` aus, um die neueste stabile Version der Engine zu installieren.
:::

### Standardmäßig aufgeklapptes Akkordeon

Verwende das Schlüsselwort `open` für Abschnitte, die zunächst geöffnet sein sollen, sich aber bei Bedarf zuklappen lassen:

```markdown
::: collapsible open title:"Systemvoraussetzungen"
1. Node.js 20+ (LTS empfohlen)
2. Paketmanager pnpm, npm oder yarn
::: /collapsible
```

::: collapsible open "Systemvoraussetzungen"
1. Node.js 20+ (LTS empfohlen)
2. Paketmanager pnpm, npm oder yarn
:::

### Umfangreiche Markdown-Inhalte

Klappbare Container nehmen beliebige Markdown-Inhalte auf, darunter Code-Snippets und verschachtelte Callouts:

````markdown
::: collapsible title:"Beispiel-Payload einer API-Antwort"
```json
{
  "status": "success",
  "data": { "version": "0.11.0" }
}
```
:::
````

::: collapsible "Beispiel-Payload einer API-Antwort"
```json
{
  "status": "success",
  "data": { "version": "0.11.0" }
}
```
:::

### Akkordeon-Gruppen (gestapelt & exklusiver Modus)

Umschließe mehrere `::: accordion`-Blöcke (oder `::: collapsible`) mit `::: accordion-group` (Alias `::: collapsible-group`), um sie in einer einheitlichen Karte mit sauberen Trennlinien zusammenzufassen. Mit dem Flag `exclusive` schließt das Öffnen eines Eintrags automatisch alle anderen:

```markdown
::: accordion-group exclusive
::: accordion open "Wie funktioniert der exklusive Modus?"
Sobald ein anderer Eintrag in dieser Gruppe geöffnet wird, schließt sich dieser Bereich automatisch.
:::
::: accordion "Kann ich ::: accordion und ::: collapsible mischen?"
Ja. Beide Namen erzeugen exakt dieselbe barrierefreie HTML-`<details>`-Struktur.
:::
:::
```

::: accordion-group exclusive
::: accordion open "Wie funktioniert der exklusive Modus?"
Sobald ein anderer Eintrag in dieser Gruppe geöffnet wird, schließt sich dieser Bereich automatisch.
:::
::: accordion "Kann ich ::: accordion und ::: collapsible mischen?"
Ja. Beide Namen erzeugen exakt dieselbe barrierefreie HTML-`<details>`-Struktur.
:::
:::

::: callout tip "Suche & KI-Indexierung" icon:sparkles
Inhalte in klappbaren Containern werden vollständig von der clientseitigen Suche indexiert und in den `llms.txt`-Kontextstream aufgenommen. KI-Agenten können auf weiterführende technische Details zugreifen, während die Oberfläche für menschliche Lesende übersichtlich bleibt.
:::
