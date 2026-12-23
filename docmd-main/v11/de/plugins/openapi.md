---
title: "OpenAPI-Plugin"
description: "Statische API-Referenzdokumentation, direkt zur Build-Zeit aus OpenAPI-3.x-Spezifikationen gerendert."
---

Das Plugin `@docmd/plugin-openapi` wandelt OpenAPI-3.x-Spezifikationsdateien (JSON oder YAML) in strukturierte, durchsuchbare API-Referenzseiten um. Getreu der Zero-JS-Runtime-Philosophie von `docmd` werden jeder Endpunkt, jede Parametertabelle und jedes Schema-Modell bereits beim Build in statisches HTML kompiliert.

![Illustration zur statischen OpenAPI-Kompilierung](/assets/images/blog/openapi-generation.webp){.size-large .align-centre}

## Konfigurationsoptionen

Konfiguriere globale Parameter für das OpenAPI-Rendering in `docmd.config.json`:

| Option | Typ | Standard | Technische Beschreibung |
| :--- | :--- | :--- | :--- |
| `info` | `boolean` | `true` | Zeigt API-Titel, Version und Beschreibung aus dem `info`-Block der Spezifikation an. |
| `download` | `boolean` | `false` | Fügt einen direkten Download-Link für die rohe JSON-/YAML-Spezifikationsdatei hinzu. |
| `summaryOnly` | `boolean` | `false` | Rendert kompakte Übersichten aus Methode und Pfad ohne vollständige Parameter-Schemas. |
| `console` | `boolean` | `true` | Rendert die fixierten mehrsprachigen Code-Snippet-Tabs (`cURL`, `JavaScript`, `Python`, `Go`) und das interaktive **Live / Mock**-API-Konsolen-Panel neben jedem Endpunkt (`tryIt` wird ebenfalls als Alias akzeptiert). |
| `allowRawHtml` | `boolean` | `false` | Erlaubt unmaskiertes Roh-HTML in Beschreibungstexten der Spezifikation. |

### Beispiel für eine globale Konfiguration

```json "docmd.config.json"
{
  "plugins": {
    "openapi": {
      "info": true,
      "download": true,
      "summaryOnly": false
    }
  }
}
```

## Verwendung & Syntax

Bette eine vollständige Spezifikation ein oder filtere auf einen einzelnen Endpunkt, entweder mit dem `::: openapi`-Container oder einem `openapi`-Codeblock:

### Container-Syntax (vollständige Spec oder einzelner Endpunkt)

```markdown
<!-- Vollständige OpenAPI-Spec rendern -->
::: openapi ./assets/openapi.yaml /:::

<!-- Einen bestimmten Endpunkt auf einer eigenen Seite rendern -->
::: openapi ./assets/openapi.yaml POST /v1/users/{id} /:::
```

### Codeblock-Syntax

````markdown
```openapi
assets/openapi.json
```
````

## API-Referenzmodus und interaktive Konsole

Jede Seite mit einem OpenAPI-Block wechselt automatisch in den **API-Referenzmodus** (oder du aktivierst ihn manuell auf eigenen Seiten über `layout: reference` im Frontmatter). Der Referenzmodus blendet das schmale rechte Inhaltsverzeichnis aus und erweitert die Fläche in den Templates Default, Classic und Summer auf ein zweispaltiges Layout:

- **Linke Spalte**: Methoden-Badge, kopierbarer Endpunkt-Pfad, Parametertabellen, Request-Body-Schemas und aufklappbare Response-Modelle.
- **Rechte fixierte Spalte**:
  - **Synchronisierte Code-Beispiele**: Automatisch generierte Snippets für `cURL`, `JavaScript`, `Python` und `Go`, die per `localStorage` über alle Endpunkte hinweg synchronisiert bleiben.
  - **Interaktive API-Konsole**: Wechsle zwischen dem **Mock**-Modus (erzeugt realistische JSON-Antworten direkt aus deinen OpenAPI-`examples` und dem `schema`, sodass statische Websites offline und ohne CORS-Probleme funktionieren) und dem **Live**-Modus (echte Browser-`fetch()`-Aufrufe mit editierbarer Server-URL, Bearer-Token, Path-/Query-/Header-Parametern, JSON-Body, HTTP-Status-Badge und gemessener Latenz).

::: callout tip "Bedingtes Laden ohne Ballast" icon:zap
OpenAPI-Stylesheets und das Skript der interaktiven API-Konsole werden NUR auf Seiten eingebunden, die tatsächlich einen OpenAPI-Block rendern. Alle anderen Seiten laden kein zusätzliches CSS oder JavaScript.
:::

### Live gerenderte Ausgabe

Unten siehst du eine interaktive Live-Darstellung von `assets/docmd-api.json`:

```openapi
assets/docmd-api.json
```

### Ausgabe der Spezifikation

Das Plugin analysiert und rendert:

* **HTTP-Methoden-Badges**: Farblich codierte Badges (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
* **Endpunkt-Pfade**: Parametrisierte Pfadangaben.
* **Parametertabellen**: Name, Position (`path`, `query`, `header`, `cookie`), Datentyp, Pflichtfeld-Kennzeichnung und Beschreibungen.
* **Request- & Response-Modelle**: Strukturierte Schema-Tabellen mit Feldtypen, Formaten, Einschränkungen und Standardwerten.
* **Beispiele & Payloads**: Request-Body- und Response-Payload-Beispiele in mehreren Formaten (`application/json`, `application/xml` usw.).
* **Gekapseltes Schema-Scrolling**: Tief verschachtelte Schema-Modelle scrollen sauber innerhalb ihres `.oa-table-wrap`-Containers, ohne das Seitenlayout horizontal zu sprengen.
* **Hinweise zu veralteten Endpunkten**: Inline-Warnungen für Endpunkte mit `deprecated: true`.

::: callout tip "Ausführung zur Build-Zeit ohne JS-Ballast" icon:zap
Alle OpenAPI-Spezifikationen werden beim Kompilieren in statisches HTML übersetzt. Zur Laufzeit werden keine schweren clientseitigen JavaScript-Bibliotheken geladen, wodurch Ladezeiten minimal bleiben und der gesamte Inhalt voll durchsuchbar ist.
:::

## Technische Kompatibilität

| Spezifikations-Feature | Kompatibilitätsstufe |
| :--- | :--- |
| OpenAPI 3.x (JSON) | Native Unterstützung |
| OpenAPI 3.x (YAML) | Unterstützt (`js-yaml`-Abhängigkeit) |
| Swagger 2.0 | Veraltet (vor dem Build in OpenAPI 3.x konvertieren) |
| Request- & Response-Beispiele | Vollständige Unterstützung (Einzel- und Mehrfachbeispiele) |
| Interne `$ref`-Schemas | Vollständige Auflösung |
| Polymorphes `oneOf` / `anyOf` | Darstellung als Union-Typen |
| Veraltete Operationen (`deprecated`) | Direkt inline unterstützt |
