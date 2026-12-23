---
title: "Parameter & Felder"
description: "Dokumentiere API-Parameter, Konfigurationsoptionen, CLI-Flags und Antwort-Payloads mit strukturierten param-Containern in docmd."
---

Der Container `param` (zusammen mit den Aliasen `field` und `response-field`) stellt strukturierte Eigenschaftsdefinitionen für API-Endpunkte, SDK-Optionen, CLI-Flags und Konfigurationsschemata dar. Er unterstützt reichhaltige Markdown-Beschreibungen, Status-Pills und beliebige Verschachtelungen für untergeordnete Objekteigenschaften.

::: callout info "Param im Vergleich zum OpenAPI-Plugin" icon:info
Verwende `::: param`, wenn du einzelne CLI-Flags, SDK-Optionen oder handgeschriebene Endpunkt-Schemata direkt in Markdown dokumentierst. Wenn du bereits eine OpenAPI-3.x- oder Swagger-Spezifikation pflegst, nutze das [OpenAPI-Plugin](/plugins/openapi) (`::: openapi ./spec.yaml /:::`), um automatisch eine vollständige Endpunkt-Dokumentation samt interaktiver API-Konsole zu erzeugen.
:::

## Container-Syntax

### Benannte Attribute

```markdown
::: param name="apiKey" type="string" required in="header" default="env.API_KEY"
Authentifizierungs-Token des Projekts, das über `Authorization: Bearer` übergeben wird.
:::
```

### Positionale Kurzform

```markdown
::: param timeoutMs number optional default="5000"
Zeitlimit für Anfragen in Millisekunden.
:::
```

## Optionen & Attribute

| Attribut / Alias | Standard | Beschreibung |
| :--- | :--- | :--- |
| `name` | 1. Positionsargument | Eigenschaftsname in fetter Monospace-Schrift. |
| `type` | 2. Positionsargument | Typ-Pill wie `string`, `number`, `boolean`, `object` oder `string[]`. |
| `in` | Kein Wert | Optionales Tag für den Ort in der Anfrage (`path`, `query`, `header`, `body`, `cookie`). |
| `required` | Aus | Zeigt ein rotes Status-Badge **required** an. |
| `optional` | Aus | Zeigt ein dezentes Status-Badge **optional** an. |
| `deprecated` | Aus | Zeigt ein bernsteinfarbenes Warn-Badge **deprecated** an. |
| `default` | Kein Wert | Standardwert in einer dezenten Pill (z. B. `default="5000"`). |
| `::: field` / `::: response-field` | Aliase | Identische Syntax zum Dokumentieren von Konfigurationsfeldern und JSON-Antwort-Payloads. |

## Live-Beispiele

### Anfrageparameter (Header, Query, verschachtelte Objekte, veraltet)

::: param name="Authorization" type="string" required in="header"
Bearer-API-Token im Format `Bearer <token>`.
:::

::: param limit number optional in="query" default="25"
Maximale Anzahl der zurückgegebenen Einträge pro Seite (`1` bis `100`).
:::

::: param name="options" type="object" optional
Optionale Einstellungen zur Steuerung des Anfrageverhaltens.

::: param name="timeoutMs" type="number" optional default="5000"
Maximale Wartezeit, bevor die Anfrage abgebrochen wird.
:::

::: param name="retries" type="integer" optional default="2"
Anzahl automatischer Wiederholungsversuche bei `5xx`-Antworten.
:::
:::

::: param name="legacyMode" type="boolean" deprecated default="false"
Aus Gründen der Abwärtskompatibilität mit v0.9-Clients beibehalten. Migriere auf `options.mode`.
:::

### Antwortfelder und Aliase

::: response-field name="status" type="string"
Gibt `"ok"` zurück, sobald der Auftrag angenommen wurde.
:::

::: field name="jobId" type="string"
Eindeutige UUID, die du an `GET /jobs/{jobId}` übergeben kannst, um den Build-Fortschritt abzufragen.
:::
