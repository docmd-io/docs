---
title: "Parameter & Felder"
description: "Dokumentieren Sie API-Parameter, Konfigurationsoptionen, CLI-Flags und Response-Felder mit strukturierten param-Containern."
---

Der `param`-Container (mit den Aliasen `field` und `response-field`) stellt strukturierte Eigenschaftsdefinitionen für API-Endpunkte, SDK-Optionen, CLI-Flags und Konfigurationsschemata dar, inklusive Status-Badges und beliebiger Verschachtelung.

::: callout info "Param vs. OpenAPI-Plugin" icon:info
Verwenden Sie `::: param` für handgeschriebene CLI-Flags, SDK-Optionen oder einzelne Endpunkt-Felder direkt in Markdown. Wenn Sie bereits eine OpenAPI-3.x- oder Swagger-Datei pflegen, nutzen Sie das [OpenAPI-Plugin](/de/plugins/openapi) (`::: openapi ./spec.yaml /:::`) für automatische Endpunkt-Doku inklusive interaktiver API-Konsole.
:::

## Unterstützte Attribute

| Attribut / Alias | Standard | Beschreibung |
| :--- | :--- | :--- |
| `name` | 1. Position | Eigenschaftsname in fettgedruckter Monospace-Schrift. |
| `type` | 2. Position | Typ-Pill wie `string`, `number`, `boolean`, `object` oder `string[]`. |
| `in` | Keine | Optionale Position (`path`, `query`, `header`, `body`, `cookie`). |
| `required` / `optional` / `deprecated` | Aus | Semantische Status-Badges (rot, neutral, gelb). |
| `default` | Keine | Standardwert als kompakte Pill (z. B. `default="5000"`). |
| `::: field` / `::: response-field` | Aliase | Identische Syntax für Konfigurations- und Antwortfelder. |

## Live-Beispiele

### Anfrageparameter (Header, Query, Verschachtelt, Veraltet)

::: param name="Authorization" type="string" required in="header"
Bearer-API-Token im Format `Bearer <token>`.
:::

::: param limit number optional in="query" default="25"
Maximale Anzahl an Einträgen pro Seite (`1` bis `100`).
:::

::: param name="options" type="object" optional
Optionale Überschreibungen für das Anfrageverhalten.

::: param name="timeoutMs" type="number" optional default="5000"
Maximale Wartezeit in Millisekunden vor Abbruch.
:::

::: param name="retries" type="integer" optional default="2"
Anzahl automatischer Wiederholungen bei `5xx`-Antworten.
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
Nur aus Kompatibilitätsgründen erhalten. Bitte auf `options.mode` umstellen.
:::

### Antwortfelder (`::: response-field` & `::: field`)

::: response-field name="status" type="string"
Gibt `"ok"` zurück, sobald der Auftrag angenommen wurde.
:::

::: field name="jobId" type="string"
Eindeutige UUID zum Abrufen des Build-Fortschritts über `GET /jobs/{jobId}`.
:::
