---
title: "Produktionsserver (docmd serve)"
description: "Betreibe docmd als Produktionsserver: einmal bauen, auf einem festen Port ausliefern, optional mit Plugin-Aktionen und MCP über HTTP."
---

`docmd serve` baut deine Website einmalig und liefert sie über einen Node.js-Prozess aus. Es ist das Produktions-Gegenstück zu `docmd dev`, ähnlich wie `preview` in Vite oder `start` in Next.js. Nutze es hinter einem Reverse Proxy, in einem Container oder überall dort, wo rein statisches Hosting nicht ausreicht, etwa wenn ein Plugin Änderungen auf die Website schreiben muss.

Für eine rein statische Website bleiben `docmd build` und ein beliebiger statischer Host (NGINX, Caddy, Vercel, ...) die einfachste Wahl.

```bash
npx @docmd/core serve [--host <address>] [--port <number>] [--config <path>]
```

## Unterschiede zum Entwicklungsserver

| | `docmd dev` | `docmd serve` |
| :--- | :--- | :--- |
| Build | Entwicklungs-Build, wird bei jeder Änderung neu gebaut | Produktions-Build, einmalig beim Start |
| File-Watcher, Live-Reload | Ja | Nein |
| Öffnet einen Browser | Ja | Nein |
| Port bereits belegt | Weicht auf den nächsten Port aus | Beendet sich mit Exit-Code 1 |
| Standard-Bind-Adresse | `127.0.0.1` | `127.0.0.1` |
| Plugin-Aktionen | Aktiv für vom Dev-Server ausgelieferte Seiten | Aus, sofern nicht über `serve.actions` aktiviert |
| Health-Endpunkt | Nein | `GET /healthz` |

Beim Start bindet `serve` zuerst den Port, leert anschließend das Ausgabeverzeichnis und baut die Website hinein. Bis dieser Build abgeschlossen ist, erhält jede Anfrage `503 Service Unavailable` mit `Retry-After: 1`. Der Start wird verweigert, falls das Ausgabeverzeichnis das Projektstammverzeichnis oder das Quellverzeichnis enthält, da diese sonst gelöscht würden. Workspaces werden derzeit noch nicht unterstützt.

`SIGTERM` und `SIGINT` fahren den Server kontrolliert herunter: Laufende Anfragen haben bis zu 4 Sekunden Zeit zum Abschluss, danach endet der Prozess mit Code 0. Auch `docmd stop` beendet laufende `serve`-Prozesse.

## Host und Port

Die Adresse wird in dieser Reihenfolge ermittelt; der erste Treffer gewinnt:

1. `--host` und `--port` über die Kommandozeile;
2. die Umgebungsvariablen `DOCMD_HOST` und `PORT`;
3. `serve.host` und `serve.port` in deiner Konfiguration;
4. die Standardwerte `127.0.0.1` und `3000`.

Um Verbindungen von anderen Rechnern oder von außerhalb eines Containers anzunehmen, binde `0.0.0.0`:

```bash
npx @docmd/core serve --host 0.0.0.0 --port 8080
```

## Konfiguration

Der gesamte `serve`-Block ist optional. Dies sind die Standardwerte:

```json "docmd.config.json"
{
  "serve": {
    "host": "127.0.0.1",
    "port": 3000,
    "actions": { "enabled": false, "origins": [], "identityHeader": null },
    "mcp": { "enabled": false, "origins": [] }
  }
}
```

| Schlüssel | Standard | Beschreibung |
| :--- | :--- | :--- |
| `host` | `127.0.0.1` | Netzwerkschnittstelle für das Binding. |
| `port` | `3000` | Port, auf dem gelauscht wird. |
| `actions.enabled` | `false` | Nimmt [Plugin-Aktionen](#plugin-aktionen) per WebSocket auf demselben Port entgegen. Nur der Wert `true` aktiviert sie. |
| `actions.origins` | `[]` | Vollständige Origins, die den Action-Socket öffnen dürfen, z. B. `https://docs.example.com`. Erforderlich, sobald Aktionen aktiv sind. |
| `actions.identityHeader` | `null` | Request-Header, den dein authentifizierender Reverse Proxy setzt. Ohne diesen Header wird jeder Schreibzugriff einer Aktion abgewiesen. |
| `mcp.enabled` | `false` | Stellt die [MCP-Tools über HTTP](#mcp-ueber-http) unter `POST /mcp` bereit. Nur der Wert `true` aktiviert sie. |
| `mcp.origins` | `[]` | Vollständige Origins, die `/mcp` aus einem Browser heraus aufrufen dürfen. |

`build` und `dev` ignorieren den `serve`-Block. `serve` prüft ihn beim Start und beendet sich mit Code 1 samt Auflistung aller Probleme, wenn ein Origin kein vollständiger `http(s)`-Origin ist (`*` wird nicht akzeptiert), wenn Aktionen ohne Origins aktiviert sind oder wenn `identityHeader` kein gültiger Header-Name ist (oder `cookie` lautet).

Das Startbanner zeigt an, welche Funktionen aktiv sind:

```text
Local Access    http://127.0.0.1:3000
Serving from    ./site
Actions         on (origins: https://docs.example.com; writes need x-auth-request-user)
MCP             on at POST /mcp (read-only; no browser origins)
```

## Endpunkte

| Pfad | Beschreibung |
| :--- | :--- |
| `GET`/`HEAD /healthz` | `200` mit `{"status":"ok","version":"<docmd version>"}`, sobald die Website gebaut ist; davor `503`. Nutze diesen Endpunkt für Container- und Load-Balancer-Health-Checks. |
| `POST /mcp` | MCP über HTTP, wenn `serve.mcp.enabled` auf `true` steht. Andernfalls ist `/mcp` ein normaler Pfad deiner Website. |
| WebSocket-Upgrade | Plugin-Aktionen, wenn `serve.actions.enabled` auf `true` steht. Andernfalls `404`. |
| Alles andere | Deine gebaute Website aus dem Ausgabeverzeichnis. |

## Plugin-Aktionen

Plugins, die `requiresLiveServer` deklarieren und `actions` registrieren (zum Beispiel [Threads](../plugins/threads)), funktionieren nur, solange ein Server sie hostet. Unter `dev` ist das immer der Fall. Unter `serve` aktivierst du es gezielt:

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  }
}
```

Bei aktiven Aktionen gilt:

* Die Website wird samt den Client-Assets der Live-Server-Plugins und der Bridge `docmd-api.js` gebaut, die sich bei Auslieferung über HTTPS per `wss://` zurückverbindet.
* Ein WebSocket-Upgrade muss einen `Origin`-Header enthalten, der in `origins` aufgeführt ist. Jeder andere oder fehlende Origin erhält `403`. Gib den öffentlichen Origin an, den deine Lesenden verwenden, nicht die interne Serveradresse.
* Lesevorgänge, Worker-Aufgaben und Rebuild-Anfragen stehen jeder akzeptierten Verbindung offen.
* Schreibvorgänge über `ctx.writeFile` und `ctx.source` erfordern eine vertrauenswürdige Identität: Sie werden abgelehnt, sofern `identityHeader` nicht gesetzt ist **und** die WebSocket-Upgrade-Anfrage diesen Header mit einem nicht-leeren Wert mitführt. Der Wert erreicht das Plugin als `ctx.caller.identity`.
* Dateien, die von einer Aktion geschrieben wurden, werden neu gebaut und allen Clients über ein `system:rebuilt`-Event mitgeteilt. `serve` lädt die Seite niemals automatisch neu.

Schlägt ein Plugin in seinem `onServerReady`-Hook fehl, beendet sich `serve` mit Code 1 und öffnet keinen Port.

### Identität hinter einem Reverse Proxy

docmd besitzt kein eigenes Login-System. `identityHeader` benennt einen Header, den ein authentifizierender Reverse Proxy jeder Anfrage hinzufügt, zum Beispiel `X-Auth-Request-User` von oauth2-proxy.

Nutze einen Header mit einer stabilen Benutzer-ID, keine E-Mail-Adresse. Plugins können diese Identität in deine Dateien schreiben: [Threads](../plugins/threads#under-docmd-serve-identity) schreibt sie in dein Markdown sowie in eine in jeder Seite eingebettete Datei und verweigert Schreibzugriffe von Identitäten, die wie eine E-Mail-Adresse aussehen.

::: callout warning "Vertraue nur einem Header, den dein Proxy kontrolliert" icon:shield-alert
docmd kann nicht feststellen, wer den Header gesetzt hat. Er ist nur dann vertrauenswürdig, wenn:

* der Proxy ihn bei jeder weitergeleiteten Anfrage setzt und jede vom Client mitgesendete Kopie entfernt;
* Clients den `serve`-Port nicht direkt erreichen können, ohne über den Proxy zu gehen (binde `127.0.0.1` oder betreibe den Port in einem privaten Netzwerk).

Trifft einer dieser Punkte nicht zu, kann jeder unter beliebiger Identität schreiben. Lass `identityHeader` ungesetzt, wenn Schreibzugriffe blockiert bleiben sollen.
:::

## MCP über HTTP {#mcp-ueber-http}

`serve.mcp.enabled: true` stellt die Werkzeuge des [MCP-Servers](../reference/mcp-server) unter `POST /mcp` bereit, sodass KI-Agenten die veröffentlichte Dokumentation ohne lokalen Checkout durchsuchen und lesen können.

```json "docmd.config.json"
{
  "serve": {
    "mcp": { "enabled": true }
  }
}
```

* **Nur lesend.** Es stehen dieselben Tools wie bei `docmd mcp` bereit, aber nichts über HTTP schreibt auf die Festplatte: `get_llms_context` liefert die `llms-full.txt` der ausgelieferten Website zurück, statt sie neu zu bauen.
* **Dieselbe Konfiguration wie der Server.** Die Tools lesen die Konfigurationsdatei, mit der `serve` gestartet wurde (inklusive `--config`), und `read_doc` gibt nur Markdown aus dem Quellverzeichnis zurück, niemals Seiten, die unter `exclude` fallen.
* **Origin-Regel.** Eine Anfrage mit `Origin`-Header, den jeder Browser bei einem `POST` sendet, muss zu `mcp.origins` passen oder erhält `403`. Eine Anfrage ohne `Origin` von einem Nicht-Browser-MCP-Client wird akzeptiert. So wird verhindert, dass fremde Websites (oder DNS-Rebinding-Angriffe) die Tools über den Browser einer lesenden Person aufrufen.
* **Transport.** Zustandsloses MCP über HTTP: eine JSON-Antwort pro `POST`, Batches erlaubt, keine Sitzungen und kein Event-Stream. Request-Bodies sind auf 1 MiB begrenzt; andere Methoden als `POST` erhalten `405`.

Der Endpunkt besitzt keine eigene Authentifizierung. Ist deine Dokumentation privat, schütze `/mcp` mit demselben Reverse Proxy wie den Rest der Website.

Beispiel zum Verbinden eines Clients wie Claude Code:

```bash
claude mcp add --transport http docmd https://docs.example.com/mcp
```

## Docker

Das offizielle [Docker-Image](./docker) startet standardmäßig `docmd serve --host 0.0.0.0`, und sein Health-Check ruft `/healthz` auf.
