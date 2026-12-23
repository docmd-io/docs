---
title: "Playground"
description: "Bette ausführbare JavaScript-Umgebungen, Live-Vorschauen für HTML-Komponenten, umschaltbare Live-/Code-Ansichten und aktive Projekt-Skripte mit dem Container ::: playground ein."
---

Der Container `::: playground` verwandelt statische Codebeispiele in interaktive, eigenständige Sandboxes. Lesende können Code direkt bearbeiten, mit einem Klick oder per Tastenkürzel ausführen, strukturierte Konsolenausgaben prüfen, zwischen Live-Ausgabe und zugrundeliegendem Code wechseln und HTML/CSS-Komponenten live ansehen.

::: callout info "Zero-Config-Architektur" icon:zap
Die Playground-Runtime besteht aus reinem Vanilla-JavaScript und CSS, ganz ohne schwere Frameworks. Seiten ohne Playgrounds laden kein einziges zusätzliches Byte.
:::

## Container-Syntax

````markdown
# Standard-Block-Container
::: playground [title:"Toolbar-Titel"] [icon:icon_name] [live] [view:"code"|"live"] [tab:"preview"|"console"]
// JavaScript- oder HTML/CSS-Code-Snippet
::: /playground # Expliziter Container-Abschluss

# Selbstschließendes eingebundenes Skript
::: playground src="./path/to/script.js" [title:"Toolbar-Titel"] [icon:icon_name] [live] /:::

# Kurzform als Codeblock
```js playground [title:"Toolbar-Titel"] [icon:icon_name] [live]
// JavaScript-Code-Snippet
```
````

## Funktionen & unterstützte Attribute

| Parameter / Attribut | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| **Titel** | `"String"` \| `title:"..."` | Abgeleitet oder `"Playground"` | Überschrift in der Symbolleiste (1. Positionsargument oder `title:"..."`). |
| **Quelldatei** | `src:PATH` \| `file:PATH` | Keine | Relativer Pfad zu einer externen Skriptdatei, die direkt in den Playground-Editor eingebettet wird. |
| **Icons** | `icon:NAME` | `"play"` | Optional. Name eines [Lucide](external:https://lucide.dev/icons)-Icons neben dem Titel (z. B. `icon:code`, `icon:cpu`, `icon:layout`). |
| **Sprache** | `lang:LANG` | Abgeleitet (`"js"`) | Explizite Sprachangabe (`js`, `html`, `css`). Wird sonst aus Dateierweiterungen oder inneren Codeblöcken abgeleitet. |
| **Automatische Ausführung** | `live` | `false` | Führt den Code beim Laden der Seite automatisch aus. |
| **Startansicht** | `view:"code"` \| `view:"live"` | `"live"` | Aktive Startansicht (`"live"` für Ausgabe/Vorschau oder `"code"`, um direkt im Editor zu starten). |
| **Ausgabe-Untertab** | `tab:"preview"` \| `tab:"console"` | `"console"` oder `"preview"` | Aktiver Ausgabe-Untertab (`"preview"` oder `"console"`). Das einfache Flag `preview` wird ebenfalls unterstützt. |
| **No-Code-Modus** | `nocode` | `false` | Blendet (oder über `code:false`) die Schaltfläche „Code“ im Kopfbereich aus und zeigt nur die Live-Vorschau an. |
| **Schreibgeschützt** | `readonly` | `false` | Sperrt den Code-Editor gegen Änderungen, erlaubt aber weiterhin die Ausführung. |
| **Layout** | `layout:"stacked"` \| `"split"` | `"stacked"` | Legt die Anordnung fest: standardmäßig ein einzelnes Panel mit Play/Code-Umschalter oder `"split"` für die Ansicht nebeneinander. |
| **Schließende Tags** | `::: /playground`, `/:::`, `:::` | Standardabschluss | Unterstützt das explizite `::: /playground`, das selbstschließende `/:::` oder das generische `:::`. |

::: callout warning "Sicherheitshinweis & Skriptausführung" icon:shield-alert
Sämtlicher Playground-Code läuft vollständig clientseitig in der Browsersitzung der Lesenden. HTML-Vorschauen werden in einem isolierten Iframe mit nicht zugänglichem Ursprung (`null`) ausgeführt und haben keinen Zugriff auf das übergeordnete DOM oder Cookies. Wenn du die automatische Ausführung per `live` nutzt, stelle sicher, dass die Snippets aus vertrauenswürdigen Dokumentationsquellen stammen.
:::

## Anwendungsbeispiele

### Interaktiver JavaScript-Runner

Standard-Block-Playground mit `console.log`, `console.info`, `console.warn` und Rückgabewerten:

````markdown
::: playground title="JavaScript-Konsole & Rückgabewert" icon:code live
```js
console.log("Hello from docmd!");
console.info("Status payload:", { status: "active", version: "0.9.9" });
console.warn("Notice: demo warning");
return "Execution completed successfully";
```
::: /playground
````

::: playground title="JavaScript-Konsole & Rückgabewert" icon:code
```js
console.log("Hello from docmd!");
console.info("Status payload:", { status: "active", version: "0.9.9" });
console.warn("Notice: demo warning");
return "Execution completed successfully";
```
::: /playground

### Live-Vorschau für HTML-Komponenten

Wenn die Sprache des Playgrounds auf `html` (oder `lang:html`) gesetzt ist, wählt der Playground automatisch den Bereich **Preview** und rendert HTML/CSS in einem isolierten Frame:

````markdown
::: playground title="Interaktive Komponenten-Vorschau" icon:layout live
```html
<div style="padding: 18px; border-radius: 10px; background: #0f172a; color: #38bdf8; font-family: system-ui, sans-serif; border: 1px solid #1e293b;">
  <div style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
    <span style="display:inline-block; width:10px; height:10px; border-radius:50%; background:#10b981;"></span>
    <strong style="color:#f8fafc; font-size:14px;">Sofortige Komponenten-Vorschau</strong>
  </div>
  <p style="margin:0 0 12px 0; font-size:13px; color:#94a3b8; line-height:1.5;">
    Wechsle über den Umschalter in der Symbolleiste zwischen der <strong>Play</strong>-Live-Darstellung und der <strong>Code</strong>-Ansicht.
  </p>
  <button style="padding:6px 14px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-size:12px; font-weight:600; cursor:pointer;" onclick="console.log('Action triggered from component preview!')">
    Konsolenausgabe auslösen
  </button>
</div>
```
::: /playground
````

::: playground title="Interaktive Komponenten-Vorschau" icon:layout live
```html
<div style="padding: 18px; border-radius: 10px; background: #0f172a; color: #38bdf8; font-family: system-ui, sans-serif; border: 1px solid #1e293b;">
  <div style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
    <span style="display:inline-block; width:10px; height:10px; border-radius:50%; background:#10b981;"></span>
    <strong style="color:#f8fafc; font-size:14px;">Sofortige Komponenten-Vorschau</strong>
  </div>
  <p style="margin:0 0 12px 0; font-size:13px; color:#94a3b8; line-height:1.5;">
    Wechsle über den Umschalter in der Symbolleiste zwischen der <strong>Play</strong>-Live-Darstellung und der <strong>Code</strong>-Ansicht.
  </p>
  <button style="padding:6px 14px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-size:12px; font-weight:600; cursor:pointer;" onclick="console.log('Action triggered from component preview!')">
    Konsolenausgabe auslösen
  </button>
</div>
```
::: /playground

### Reaktive Variablen & Integration der docmd-Runtime

Playgrounds können auf das globale Laufzeitobjekt `window.docmd` und reaktive Variablen zugreifen:

````markdown
::: playground title="Explorer für reaktive Variablen" icon:sparkles live
```js
const buildYear = docmd.var.get("docmd.buildYear");
const siteTitle = docmd.var.get("site.title");

console.log("Site Title:", siteTitle);
console.log("Build Year:", buildYear);

// Eine clientseitige reaktive Variable ändern
docmd.var.set("user.plan", "Enterprise");
console.info("Updated user plan to:", docmd.var.get("user.plan"));
return `Current Year: ${buildYear}`;
```
::: /playground
````

::: playground title="Explorer für reaktive Variablen" icon:sparkles
```js
const buildYear = docmd.var.get("docmd.buildYear");
const siteTitle = docmd.var.get("site.title");

console.log("Site Title:", siteTitle);
console.log("Build Year:", buildYear);

// Eine clientseitige reaktive Variable ändern
docmd.var.set("user.plan", "Enterprise");
console.info("Updated user plan to:", docmd.var.get("user.plan"));
return `Current Year: ${buildYear}`;
```
::: /playground

### Startansicht im Code-Editor

Konfiguriere den Playground so, dass er beim Laden der Seite direkt im Code-Editor öffnet, während der „Play“-Umschalter jederzeit griffbereit bleibt:

````markdown
::: playground view:"code" title="Fakultäts-Algorithmus (Code zuerst)" icon:code live
```js
// Fakultät rekursiv berechnen
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const num = 5;
const result = factorial(num);
console.log(`Factorial of ${num} is:`, result);
return result;
```
::: /playground
````

::: playground view:"code" title="Fakultäts-Algorithmus (Code zuerst)" icon:code
```js
// Fakultät rekursiv berechnen
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const num = 5;
const result = factorial(num);
console.log(`Factorial of ${num} is:`, result);
return result;
```
::: /playground

### Direkt eingebundenes Skript aus dem Repository

Verweise über das Attribut `src` direkt auf ein aktives Skript in deinem Repository:

````markdown
::: playground src="./snippets/counter.js" title="Eingebundenes Skript" icon:cpu live /:::
````

::: playground src="./snippets/counter.js" title="Eingebundenes Skript" icon:cpu /:::

::: callout tip "Kontinuierliche Code-Synchronisation" icon:refresh-cw
Bei Verwendung von `src="./path/to/file"` löst `docmd` die Datei zur Build-Zeit relativ zur Dokumentationsseite oder zum Workspace-Stammverzeichnis auf. Ändert sich deine Codebasis, aktualisieren sich deine Beispiele beim nächsten Build automatisch ohne manuelle Anpassung. Fehlt eine Quelldatei oder wurde sie verschoben, zeigt `docmd` ein sauberes Warnbanner an, ohne den Build fehlschlagen zu lassen.
:::

### Kurzform als Codeblock

Für schnelle Snippets ohne Container-Verschachtelung hängst du `playground` einfach direkt an einen gewöhnlichen Markdown-Codeblock an:

````markdown
```js playground title="Schneller Fibonacci-Runner" icon:zap
function fib(n) {
  return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

console.log("Fib(10) =", fib(10));
return fib(10);
```
````

```js playground title="Schneller Fibonacci-Runner" icon:zap
function fib(n) {
  return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

console.log("Fib(10) =", fib(10));
return fib(10);
```

## Tastenkürzel

Der Playground-Editor bietet gewohnte IDE-Tastenkürzel für schnelles Ausprobieren:

| Tastenkürzel | Beschreibung |
| :--- | :--- |
| <kbd class="docmd-kbd">Cmd</kbd> + <kbd class="docmd-kbd">Enter</kbd> / <kbd class="docmd-kbd">Ctrl</kbd> + <kbd class="docmd-kbd">Enter</kbd> | Führt den aktiven Codeblock aus. |
| <kbd class="docmd-kbd">Tab</kbd> | Fügt eine Einrückung von zwei Leerzeichen ein, statt den Browser-Fokus weiterzuschalten. |
| <kbd class="docmd-kbd">Shift</kbd> + <kbd class="docmd-kbd">Tab</kbd> | Rückt die aktuelle Zeile oder Auswahl wieder aus. |

## Weiterführende Dokumentation

Ausführliche technische Details zu AST-Parsing-Hooks, der Skriptauflösung zur Build-Zeit, Fehlertoleranz und globalen Plugin-Optionen findest du in der **[Architektur & technischen Referenz des Playground-Plugins](../../plugins/playground.md)**.
