---
title: "Einen KI-Assistenten ohne eigenes Backend mit Cloud Relay zu statischen Docs hinzufügen"
description: "Verbinde statische Dokumentation auf GitHub Pages, Cloudflare oder Netlify in fünf Minuten über die Cloud-Konfiguration auf oberster Ebene mit einem faktenbasierten BYOK-KI-Assistenten."
layout: article
date: "2026-12-22"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["KI", "Cloud Relay"]
cover: "/assets/images/blog/ai-assistant-setup.webp"
backLabel: "Zurück zum Blog"
---

Statische Hosting-Plattformen wie GitHub Pages, Cloudflare Pages und Netlify sind günstig, ausfallsicher und schnell. Sobald man jedoch einen KI-Chat-Assistenten integrieren will, muss man oft API-Gateways aufsetzen, Secrets rotieren und Proxy-Server warten. **Cloud Relay** macht diese Backend-Schicht überflüssig: Deine Markdown-Site bleibt zu 100 % statisch, während dein eigener verschlüsselter KI-Provider-Schlüssel fundierte Fragen über ein auf deine Origin beschränktes Relay beantwortet.

## Warum die Cloud-Konfiguration auf oberster Ebene zählt

In `docmd` v0.11 ist `@docmd/plugin-ai` opt-in, sodass reine Dokumentationsseiten keinerlei KI-Skripte oder -CSS ausliefern. Wenn du den Assistenten aktivieren möchtest, reicht ein einziger `cloud`-Block auf oberster Ebene in `docmd.config.json`:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": false,
      "greeting": "Ask anything about our SDK, CLI, or deployment setup.",
      "suggestions": [
        "How do I configure multi-project workspaces?",
        "How does offline semantic search work?"
      ]
    }
  }
}
```

## Deinen BYOK-Provider-Schlüssel verbinden

::: steps
1. Melde dich unter [cloud.docmd.io](https://cloud.docmd.io) an und lege ein Projekt für deine Dokumentationsseite an.
2. Öffne im Projekt den Tab **Configuration**, füge deine Produktions-Domain hinzu (zum Beispiel `docs.acme.dev`) und lasse Localhost-Tests nur aktiviert, solange du lokal entwickelst.
3. Wähle einen beliebigen offiziellen Anbieter, der von `aiplug` unterstützt wird (OpenAI, Anthropic, Google Gemini, Groq, DeepSeek oder OpenRouter), suche ein schnelles Modell aus, füge deinen API-Schlüssel ein und klicke auf **Test connection**.
4. Kopiere die generierte `projectId` aus dem Bereich **Integration** in deine `docmd.config.json` und führe `npx @docmd/core build` aus.
:::

Dein Provider-Schlüssel wird in Cloud Relay verschlüsselt gespeichert und taucht niemals im kompilierten HTML oder im Client-JavaScript auf.

## Antwortlatenz mit Thinking-Steuerung feinjustieren

Reasoning-Modelle verbringen zusätzliche Sekunden damit, versteckte Thinking-Tokens zu erzeugen, bevor das erste Wort gestreamt wird. In einem schnellen Dokumentations-Popover wirkt das schnell träge. `docmd` setzt standardmäßig `thinking: false`, sodass Antworten sofort zu streamen beginnen.

Wenn deine Dokumentation dichte mathematische Beweise oder komplexes Architektur-Debugging behandelt, bei dem tieferes Nachdenken wichtiger ist als maximale Geschwindigkeit, kannst du den Modus gezielt einschalten:

```json "docmd.config.json"
{
  "cloud": {
    "projectId": "docmd_your_project_id",
    "assistant": {
      "enabled": true,
      "thinking": "low"
    }
  }
}
```

## Echte Leserfragen auswerten

Nach dem Deployment öffnest du den Tab **Analytics** in Cloud Relay, um die Gesamtzahl der Anfragen, die durchschnittliche Latenz und die am häufigsten angefragten Dokumentationsseiten zu verfolgen. Seiten, die immer wieder ähnliche Fragen im Assistenten auslösen, sind das deutlichste Signal dafür, dass eine Überschrift, ein Beispiel oder eine Fehlermeldung in deinen Docs nachgeschärft werden sollte.

## Weiterführend

- [Cloud-Relay-Konfiguration](../configuration/cloud.md)
- [Referenz zum KI-Assistenten-Plugin](../plugins/ai.md)
- [aiplug-Anbieterverzeichnis](/aiplug/)
