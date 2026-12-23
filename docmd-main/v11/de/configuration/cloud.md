---
title: "Cloud Relay"
description: "Verbinde deine statische Dokumentationsseite über den Cloud-Konfigurationsschlüssel auf oberster Ebene mit Cloud Relay und deinen eigenen BYOK-Provider-Zugangsdaten."
type: guide
---

Die `cloud`-Konfiguration auf oberster Ebene verbindet deine statische `docmd`-Site mit **[Cloud Relay](https://cloud.docmd.io)**, sodass Lesende einen faktenbasierten KI-Assistenten nutzen können, ohne dass du Backend-Server deployen oder warten musst. Deine API-Schlüssel für KI-Anbieter werden in Cloud Relay verschlüsselt gespeichert (BYOK), auf deine konfigurierten Domains beschränkt und erscheinen niemals in clientseitigen Bundles.

![Architektur des Cloud-Relay-KI-Assistenten](/assets/images/blog/ai-assistant-setup.webp){.size-large .align-centre}

## Minimale Konfiguration

Erstelle ein Projekt unter [cloud.docmd.io](https://cloud.docmd.io), hinterlege deinen KI-Anbieter-Schlüssel (OpenAI, Anthropic, Google Gemini, Groq, OpenRouter oder einen anderen über `aiplug` unterstützten Anbieter) und füge deine Projekt-ID in `docmd.config.json` ein:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": true
  }
}
```

Sobald `cloud.projectId` und `cloud.assistant` gesetzt sind, aktiviert `docmd` automatisch `@docmd/plugin-ai` und leitet Anfragen mit fundiertem Kontext aus dem Suchindex deiner Website an `https://api.docmd.io/v1/ai/chat` weiter.

::: callout tip "Opt-in beim Laden von Assets" icon:sparkles
Wenn `cloud.assistant` auf `false` steht (Standard) und `plugins.ai` nicht konfiguriert ist, erzeugt `docmd` keinerlei Skripte oder Stylesheets für den KI-Assistenten in deinem Build.
:::

## Konfigurationsoptionen

| Eigenschaft | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `cloud.projectId` | `string` | `""` | Projektkennung von [cloud.docmd.io](https://cloud.docmd.io) (älterer Alias: `siteId`). |
| `cloud.assistant` | `boolean \| object` | `false` | Setze `true` für Standardwerte oder übergib ein Optionsobjekt, um Prompts, Position, Thinking-Modus oder Endpunkt anzupassen. |
| `cloud.assistant.thinking` | `boolean \| string` | `false` | Steuert Reasoning-/Thinking-Tokens des Modells. Standardmäßig deaktiviert (`false`) für schnelle Antworten; setze `true` oder `"low" \| "medium" \| "high"` zur gezielten Aktivierung. |
| `cloud.assistant.endpoint` | `string` | `"https://api.docmd.io/v1/ai/chat"` | Überschreibt die Relay-URL, wenn Anfragen über einen eigenen Proxy oder selbst gehosteten Server laufen sollen. |
| `cloud.assistant.greeting` | `string` | Standard-Begrüßung | Begrüßungsnachricht im Chat-Fenster des Assistenten. |
| `cloud.assistant.placeholder` | `string` | Standard-Platzhalter | Platzhaltertext für das Eingabefeld. |
| `cloud.assistant.suggestions` | `string[]` | `[]` | Schnellstart-Prompt-Chips, die vor der ersten Nachricht angezeigt werden. |
| `cloud.assistant.systemPrompt` | `string` | Integrierter Grounding-Prompt | Eigene Anweisungen, die an den System-Prompt des Assistenten angehängt werden. |
| `cloud.assistant.position` | `string` | `"bottom-center"` | Position des schwebenden Auslösers, wenn er nicht im TOC-Rail des Default-Templates angedockt ist (`"bottom-center"`, `"bottom-right"`, `"bottom-left"`). |

## Verhalten des Assistenten anpassen

Übergib ein Objekt an `cloud.assistant`, um Vorschläge anzupassen, den Thinking-Modus für Reasoning-Modelle zu aktivieren oder das Verhalten weiter abzustimmen:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "Ask anything about our API or SDKs.",
      "suggestions": [
        "How do I authenticate API requests?",
        "Show a webhook verification example"
      ]
    }
  }
}
```

## Origin-Steuerung und Analysen

Im Cloud-Relay-Portal bietet dir jedes Projekt folgende Möglichkeiten:

- **Erlaubte Domains einschränken**: Es werden nur Anfragen von deinen hinterlegten Domains (plus Localhost während der Entwicklung) akzeptiert.
- **Einheitliche Analysen einsehen**: Sieh dir die Gesamtzahl der Anfragen, die durchschnittliche Latenz, die am häufigsten angefragten Dokumentationsseiten sowie projektbezogene Anfrageprotokolle über bis zu 5 kostenlose Workspaces hinweg an.
- **Anbieterverbindungen testen**: Prüfe deinen BYOK-API-Schlüssel und das ausgewählte Modell direkt im Tab „Configuration“ des Projekts vor der Veröffentlichung.

## Weiterführend

::: grids
    ::: grid
        ::: tile "KI-Assistenten-Plugin" url:"../plugins/ai.md" icon:"sparkles" description:"Vollständige Optionsreferenz, selbst gehostetes BYOK-Server-Setup und Retrieval-Pipeline." /:::
    :::
    ::: grid
        ::: tile "aiplug-Bibliothek" url:"/aiplug/" icon:"plug" description:"Entdecke alle über 434 offiziellen KI-Anbieter, die von Cloud Relay unterstützt werden." /:::
    :::
    ::: grid
        ::: tile "Cloud-Relay-Portal" url:"https://cloud.docmd.io" icon:"external-link" description:"Erstelle ein kostenloses Projekt, verbinde deinen BYOK-Schlüssel und sieh Analysen ein." /:::
    :::
:::
