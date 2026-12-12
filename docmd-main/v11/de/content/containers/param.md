---
title: "Parameter & Felder"
description: "Dokumentieren Sie API-Parameter, Konfigurationsoptionen, CLI-Flags und Antwortfelder strukturiert in docmd."
---

Der `param`-Container (samt der Aliase `field` und `response-field`) stellt Eigenschaften für API-Endpunkte, SDK-Optionen, CLI-Flags und Konfigurationsschemas strukturiert dar und unterstützt verschachtelte Kind-Felder.

## Container-Syntax

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
Authentifizierungs-Token im Header `Authorization: Bearer`.
:::
```

## Unterstützte Attribute

| Attribut | Beschreibung |
| :--- | :--- |
| `name` | Eigenschaftsname in Monospace (1. Positionsargument). |
| `type` | Typ-Badge wie `string`, `number`, `boolean`, `object` (2. Positionsargument). |
| `in` | Optionale Position (`path`, `query`, `header`, `body`, `cookie`). |
| `required` / `optional` / `deprecated` | Semantische Status-Badges. |
| `default` | Standardwert als dezenter Hinweis. |
| Aliase | `::: field` und `::: response-field` teilen dieselbe Syntax. |

## Live-Beispiel

::: param name="apiKey" type="string" required in="header" default="env.DOCMD_KEY"
Ihr Projekt-API-Schlüssel im Header `Authorization: Bearer`.
:::

::: param name="options" type="object" optional
Optionale Anfrage-Einstellungen.

::: param name="timeoutMs" type="number" optional default="5000"
Maximales Zeitlimit in Millisekunden.
:::
:::
