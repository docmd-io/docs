---
title: "Threads-Plugin"
description: "Inline-Kommentare und Review-Threads, direkt in deinen Markdown-Dateien gespeichert. Funktioniert unter docmd dev und docmd serve, optional mit Git-Sync."
---

Mit dem Plugin `@docmd/plugin-threads` können Leser Text auf einer Seite markieren und kommentieren. Kommentare werden direkt in der Markdown-Datei der jeweiligen Seite in `::: threads`-Blöcken gespeichert. Eine Datenbank ist nicht nötig: Kommentare leben in deinem Repository, direkt neben dem Text, auf den sie sich beziehen.

Kommentare beginnen als private Entwürfe. Wer kommentiert, veröffentlicht sie gesammelt als ein **Review**, ähnlich wie bei einem Code-Review. Unter [`docmd serve`](../deployment/docmd-serve) sind Kommentare an die Identität gekoppelt, die dein Reverse Proxy übermittelt; es gelten Berechtigungen, und veröffentlichte Reviews können direkt auf einen Git-Branch committet und gepusht werden.

Ursprünglicher Autor: [@svallory](external:https://github.com/svallory)

::: callout info "Alpha-Release" icon:flask
Dieses Plugin befindet sich aktuell in der Alpha-Phase. Kern-APIs und Speicherschemas sind stabil, während die UI-Komponenten noch aktiv weiterentwickelt werden.
:::

## Installation

```bash
npx @docmd/core add threads
```

Aktiviere die Threads-Konfiguration in `docmd.config.json`. Ohne zusätzliche Optionen gelten automatisch alle Standardwerte:

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "sidebar": true,
      "autoPublish": {
        "seconds": 180,
        "startOn": true
      }
    }
  }
}
```

Alle verfügbaren Einstellungen findest du in der [Optionsreferenz](#options-reference).

### Wo es läuft

Threads benötigt einen Live-Server: Die Seite kommuniziert über einen WebSocket mit dem Server, um Kommentare zu lesen und zu schreiben.

* **`docmd dev`**: immer aktiv. Jeder Nutzer des Dev-Servers kann kommentieren. Man gibt einfach einen Namen ein, und es werden keine Berechtigungen geprüft.
* **`docmd serve`**: aktiv, sobald [`serve.actions`](../deployment/docmd-serve#plugin-actions) eingeschaltet ist. Kommentierende werden über deinen Reverse Proxy identifiziert, und es gelten die [Berechtigungen](#under-docmd-serve-permissions).
* **`docmd build`**: die Kommentar-Oberfläche wird in statischen Builds weggelassen. Bestehende `::: threads`-Blöcke und `==text=={t-...}`-Markierungen werden dennoch sauber geparst. Setze `"devOnly": false` unter `plugins.threads`, um die Client-Assets trotzdem mitzubündeln.

## Interaktive Vorschau

Text mit verknüpften Diskussionen erhält <span class="threads-preview-highlight">farbige Inline-Markierungen</span>. Thread-Karten werden darunter dargestellt:

<div class="threads-preview-card">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;vor 2 T.</div>
    <div class="threads-preview-body">Dieser Abschnitt könnte ein Diagramm vertragen, das die Architektur erklärt. Was meinst du?</div>
  </div>
  <div class="threads-preview-comment threads-preview-reply">
    <div class="threads-preview-avatar">B</div>
    <div class="threads-preview-meta"><strong>Bob</strong>&nbsp;·&nbsp;vor 1 T.</div>
    <div class="threads-preview-body">Gute Idee - ich füge ein Mermaid-Flussdiagramm hinzu. Funktioniert <code>sequenceDiagram</code> hier?</div>
    <div class="threads-preview-reactions">
      <div class="threads-preview-reaction">+1 <span>2</span></div>
      <div class="threads-preview-reaction">Idee <span>1</span></div>
    </div>
  </div>
  <div class="threads-preview-comment threads-preview-reply">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;vor 12 Std.</div>
    <div class="threads-preview-body">Perfekt. Ein einfaches Flussdiagramm wäre ideal.</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ Neuer Kommentar</div>
  </div>
</div>

Weitere Markierungen wechseln automatisch durch <span class="threads-preview-highlight-blue">unterschiedliche Farbpaletten</span>:

<div class="threads-preview-card threads-preview-card-blue">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">C</div>
    <div class="threads-preview-meta"><strong>Charlie</strong>&nbsp;·&nbsp;vor 3 T.</div>
    <div class="threads-preview-body">Sollten wir hier die Abwärtskompatibilität erwähnen?</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ Neuer Kommentar</div>
  </div>
</div>

Erledigte Diskussionen erscheinen abgedunkelt:

<div class="threads-preview-card threads-preview-card-resolved">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;vor 5 T.&nbsp;&nbsp;<span class="threads-preview-resolved-badge">Erledigt</span></div>
    <div class="threads-preview-body">Tippfehler im Konfigurationsbeispiel behoben.</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ Neuer Kommentar</div>
  </div>
</div>

Ein rechts angedockter Tab-Auslöser <span class="threads-preview-fab"><span class="threads-preview-fab-badge">2</span></span> sitzt am rechten Rand des Viewports und zeigt die Anzahl offener Threads an. Fährst du mit der Maus über markierten Text, erscheint eine Inline-Vorschaukarte direkt im Inhalt; ein Klick auf den Tab öffnet das Diskussions-Panel. Threads bleiben beim Öffnen und Schließen des Panels erhalten, ohne dass die Seite neu geladen werden muss.

## Wie Kommentare gespeichert werden

Veröffentlichte Kommentare werden direkt in die zugehörige Seite geschrieben. Der markierte Text erhält eine Markierung mit der Thread-ID, und die Threads landen in einem `::: threads`-Block:

```markdown
# Engine Overview

Core architecture features ==highlighted text=={t-a1b2c3d4} with an attached thread.

::: threads
  ::: thread t-a1b2c3d4
    ::: anchor
      highlighted text
    :::

    ::: comment c-e5f6a7b8 "Alice" "2026-04-09" by alice review r-1a2b3c4d
      This text requires additional technical detail.
    :::
    ::: comment c-d9e0f1a2 "Bob" "2026-04-10" reply-to c-e5f6a7b8 by bob review r-5e6f7a8b
      Updated with extra specifications.

      ::: reactions
        - 👍 Alice Smith {alice}, Bob {8812031}
      :::
    :::
  :::
:::
```

* `::: thread <id>` enthält einen einzelnen Thread. Ein erledigter Thread lautet `::: thread <id> resolved "<name>" "<date>"`.
* `::: anchor` bewahrt den zitierten Text auf, damit der Thread auch dann noch zeigt, worum es ging, wenn der Text später geändert wird.
* `::: comment <id> "<name>" "<date>"` ist ein einzelner Kommentar. Darauf können in dieser Reihenfolge `reply-to <id>`, `edited "<date>"`, `by <author key>` und `review <review id>` folgen, jeweils nur wenn gesetzt.
* `by` ist der Autoren-Schlüssel der kommentierenden Person: unter `docmd serve` die Identität, die dein Proxy sendet. `review` ist das Review, mit dem der Kommentar veröffentlicht wurde.
* Eine Seite kann mehrere `::: threads`-Blöcke enthalten. Alle werden eingelesen. Neue Threads landen im letzten Block; ein neuer Block wird nur dann am Seitenende angefügt, wenn die Seite noch keinen besitzt. Ein `::: threads`-Beispiel innerhalb eines Codeblocks (wie oben) wird ignoriert.

Ältere Seiten ohne `by`, `review` oder `::: anchor` werden weiterhin wie gewohnt geparst.

#### Reaktionen im Markdown

Ein `::: reactions`-Block enthält eine Zeile pro Emoji. Jede reagierende Person wird mit Anzeigename und Identitätsschlüssel in geschweiften Klammern gespeichert:

```markdown
::: reactions
- 👍 Alice Smith {alice}, Bob {8812031}
- 🎉 Alice Smith {alice}
:::
```

Der Schlüssel unterscheidet zwei Personen mit demselben Namen, und bei einer Umbenennung bleiben deine Reaktionen erhalten. Die Zeichen `\`, `,`, `{` und `}` innerhalb eines Namens oder Schlüssels werden mit einem Backslash maskiert. In der Oberfläche werden nur die Namen angezeigt.

Ältere Zeilen, die nur Namen enthalten (`- 👍 Alice, Bob`), werden weiterhin gelesen. Diese Personen haben keinen Schlüssel, daher werden ihre Namen nicht verlinkt. Solche Zeilen werden nicht pauschal umgeschrieben.

Ein Kommentartext darf keine Zeile enthalten, die eine `:::`-Container-Begrenzung ist, da dies das Markup der Seite beschädigen könnte. Solche Kommentare werden mit `threads/invalid` abgewiesen.

## Entwürfe und Reviews

Kommentare werden nicht sofort in die Seite geschrieben. Jeder neue Thread, jede Antwort, Bearbeitung, Löschung, Erledigung und Reaktion landet zunächst im privaten **Entwurfs-Journal** der kommentierenden Person. Nur sie selbst sieht ihre Entwürfe, gekennzeichnet mit einem Entwurfs-Badge. Andere Leser sehen die Seite im veröffentlichten Zustand.

Beim Veröffentlichen werden alle Entwürfe auf einmal als ein einziges **Review** in die Seiten geschrieben. Entweder werden alle betroffenen Seiten geschrieben oder gar keine. Falls das Ziel eines Entwurfs inzwischen nicht mehr existiert (zum Beispiel, weil jemand den Thread gelöscht hat), wird diese Änderung übersprungen und der Rest veröffentlicht.

### Auto-Publish- und Sammel-Modus

Jede kommentierende Person hat einen Modus, der in ihrem Journal gespeichert wird:

* **Auto**: Entwürfe werden `autoPublish.seconds` nach der letzten Änderung automatisch veröffentlicht (standardmäßig 180 Sekunden). Der Countdown erscheint im Review-Bereich und bleibt auch nach einem Neuladen der Seite erhalten.
* **Collect**: Entwürfe warten, bis die Person auf **Publish** klickt.

Über den Play-/Pause-Button lässt sich zwischen beiden Modi wechseln. `autoPublish.startOn` legt fest, in welchem Modus neue Kommentierende starten (`true` steht für Auto). Setze `autoPublish` auf `false`, um die Website ausschließlich im Sammel-Modus zu betreiben: Dann gibt es keinen Play-/Pause-Button und nichts wird automatisch veröffentlicht.

### Review-Titel und Zusammenfassung

Solange unveröffentlichte Kommentare vorliegen, zeigt der Review-Bereich die Felder **Review title** und **Summary** an. Beim Speichern startet der Auto-Publish-Countdown neu.

* Der Titel ist einzeilig und höchstens 120 Zeichen lang. Ohne Eingabe erhält das Review einen Standardtitel wie `Comments by Alice: 3 comments on Engine Overview, +1 page`.
* Die Zusammenfassung ist optional, behält Zeilenumbrüche bei und wird auf 2000 Zeichen begrenzt.
* Bei aktivem [Git-Sync](#git-sync) wird der Titel als Commit-Betreff und die Zusammenfassung als Commit-Text verwendet.

Das nächste Review beginnt wieder mit leerem Titel und leerer Zusammenfassung.

### Ein Review verwerfen

* **Dein offenes Review**: **Discard** verwirft nach einer Rückfrage alle deine unveröffentlichten Kommentare. Keine Seite wird verändert.
* **Ein veröffentlichtes Review**: Die Autorin bzw. der Autor oder ein Admin kann es im Tab „Reviews“ verwerfen. Die darin gestarteten Threads werden samt Antworten und Markierungen entfernt. Hinzugefügte Antworten werden entfernt. Bearbeitungen, Löschungen, Erledigungen und Reaktionen werden rückgängig gemacht. Das Review bleibt mit dem Status „Discarded“ in der Liste.

Unter `docmd dev` kann jeder jedes Review verwerfen.

### Bearbeiten, reagieren und löschen

* **Bearbeiten** steht bei deinen eigenen Kommentaren zur Verfügung. In einem Review ist eine Bearbeitung ein normaler Entwurf: Der Kommentar zeigt sie bis zur Veröffentlichung als ausstehende Änderung an, und veröffentlichte Bearbeitungen erhalten die Markierung „edited“. Unter `docmd serve` dürfen Admins auch fremde Kommentare bearbeiten.
* **Löschen** steht bei eigenen Kommentaren, bei eigenen Entwürfen sowie für Admins zur Verfügung. Siehe [Berechtigungen](#under-docmd-serve-permissions).
* **Reaktionen** erscheinen an jedem Kommentar. Klicke auf ein Emoji, um zu reagieren, und klicke erneut, um die Reaktion zurückzunehmen. Beim Überfahren einer Reaktion siehst du, wer reagiert hat. Auch Reaktionen sind Entwürfe und gehen mit deinem nächsten Review hinaus.

### Reaktionen

Lege in `plugins.threads.reactions` fest, mit welchen Emojis reagiert werden darf:

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "reactions": {
        "emoji": ["👍", "👎", "😄", "🎉", "😕", "❤️", "🚀", "👀"],
        "restricted": false
      }
    }
  }
}
```

Beide gezeigten Werte entsprechen dem Standard.

* `emoji` ist die Schnellauswahl, die an jedem Kommentar erscheint. Sie enthält 1 bis 20 verschiedene einzelne Emojis (Hauttöne, Flaggen und zusammengesetzte Emojis zählen jeweils als eines).
* Mit `restricted: false` öffnet ein **+**-Button hinter den Reaktionen einen vollständigen Emoji-Picker, sodass jedes beliebige Emoji gewählt werden kann. Der Picker und seine Daten werden direkt mit deiner Website ausgeliefert (ohne CDN) und erst beim ersten Klick geladen.
* Mit `restricted: true` stehen nur die Emojis aus `emoji` bereit, es gibt keinen **+**-Button, und der Server lehnt jedes andere Emoji mit `threads/reaction-not-allowed` ab. Eine bereits vorhandene Reaktion lässt sich immer zurücknehmen, auch wenn ihr Emoji nicht mehr in der Liste steht.

Um nur drei Emojis zu erlauben:

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "reactions": { "emoji": ["👍", "❤️", "🎉"], "restricted": true }
    }
  }
}
```

### Profillinks

Setze `plugins.threads.profileUrl`, um Personennamen in Links zu ihren Profilen umzuwandeln. Das gilt für Kommentar-Autoren, reagierende Personen und Review-Autoren.

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "profileUrl": "https://github.com/{id}"
    }
  }
}
```

Der Wert ist eine absolute `http:`- oder `https:`-URL mit `{id}`. `{id}` wird durch den URL-kodierten Autoren-Schlüssel der Person ersetzt. Standardmäßig ist der Wert `null` (keine automatischen Links).

Setze diese Option nur, wenn die Autoren-Schlüssel von deinem Identity Provider stammen, etwa GitHub-Benutzernamen hinter einem Proxy mit vertrauenswürdigen Headern. Unter `docmd dev` wählt der Browser den Schlüssel selbst, sodass ein automatischer Link auf beliebige Eingaben zeigen würde.

* Links werden beim Rendern der Seite aus `authors.json` und dem Muster berechnet. Das Markdown speichert niemals einen Link.
* „Resolved by“ zeigt immer nur einen Namen an, niemals einen Link.
* Jeder Link erhält `rel="nofollow noopener ugc"`.
* Auch die ohne JavaScript gerenderte Seite enthält dieselben Links zum Stand des letzten Builds.

### Die Profillink-Einstellung

Jede Person legt im Identitäts-Panel selbst fest, wohin ihr eigener Name verlinkt:

| Auswahl | Wirkung |
| :--- | :--- |
| Automatisch | Nutzt `profileUrl`, sofern von der Website konfiguriert. |
| Eigener Link | Eine eigene `http:`- oder `https:`-URL mit höchstens 2048 Zeichen. |
| Kein Link | Der Name wird niemals verlinkt. |

Die Auswahl wird in `.threads/authors.json` unter `link` gespeichert und gilt überall, wo der Name erscheint. Fehlt der Eintrag, gilt „Automatisch“; ein String ist der eigene Link; `false` bedeutet kein Link. Ein eigener Link ist eine Selbstauskunft der Person und wird nicht verifiziert.

```json ".threads/authors.json"
{
  "alice": { "name": "Alice", "link": "https://example.com/alice" },
  "bob": { "name": "Bob", "link": false }
}
```

## Theming und eigene Komponenten

### CSS-Variablen und Styling

Die Oberfläche besteht aus Web Components im Shadow DOM, sodass das CSS deiner Website nicht ungewollt hineinwirkt. Das Styling erfolgt über `--threads-*`-CSS-Custom-Properties. Das Plugin mappt diese automatisch aus den Template- und Theme-Variablen von `docmd` im hellen und dunklen Modus, sodass sich Threads ganz ohne Einrichtung in dein Design einfügen.

Du kannst jedes Token auf `:root`, `body`, `threads-app` oder einem beliebigen übergeordneten Element überschreiben:

```css
:root {
  --threads-accent: #7c3aed;
  --threads-radius: 2px;
  --threads-panel-width: 420px;
}
```

Die Tokens sind in diese Gruppen gegliedert:

| Gruppe | Tokens |
| :--- | :--- |
| Flächen | `--threads-surface`, `-surface-raised`, `-surface-muted` |
| Text | `--threads-fg`, `-fg-strong`, `-fg-muted` |
| Rahmen und Fokus | `--threads-border`, `-border-strong`, `-focus` |
| Akzent und Status | `--threads-accent`, `-accent-strong`, `-accent-soft`, `-on-accent`, `-danger`, `-danger-soft`, `-draft` |
| Markierungen | `--threads-hl-<colour>` und `-hl-<colour>-strong`, für yellow, blue, green, pink, purple, orange und neutral |
| Typografie | `--threads-font`, `-font-mono`, `-font-size`, `-font-size-sm`, `-line-height` |
| Form | `--threads-radius`, `-radius-lg`, `-shadow`, `-shadow-lg`, `-control-height`, `-control-height-sm` |
| Layout | `--threads-panel-width`, `-z-panel`, `-z-fab` |

Für feinere Anpassungen bietet jede Komponente `::part()`-Hooks:

```css
threads-comment::part(author) { font-weight: 700; }
threads-button::part(base) { text-transform: uppercase; }
```

Die einzelnen Parts jeder Komponente sind in der [Paket-README](https://github.com/docmd-io/docmd/blob/main/packages/plugins/threads/README.md#theming) aufgelistet.

::: callout warning "Breaking Change für Websites mit den alten Variablen" icon:triangle-alert
Die `--tc-*`-Variablen wurden entfernt, und Shoelace wird nicht mehr verwendet oder geladen. Falls deine Website `--tc-*`-Variablen setzt oder Shoelace-Parts für die Threads-UI stylt, stelle bitte auf die `--threads-*`-Tokens um.
:::

### Komponenten außerhalb von docmd verwenden

Die Bausteine der Oberfläche (`threads-button`, `threads-dialog`, `threads-editor`, `threads-reactions` und `threads-comment`) sind reguläre Custom Elements. Du kannst sie auch außerhalb von `docmd` in jedem beliebigen Framework nutzen:

```js
import '@docmd/plugin-threads/components';
import '@docmd/plugin-threads/threads.css'; // optional: übernimmt die Tokens aus deinem Theme
```

Ohne das Stylesheet fällt jede Komponente auf integrierte helle Standardwerte zurück. Du kannst die `--threads-*`-Tokens auch selbst setzen. Jedes Tag wird nur registriert, wenn es noch nicht definiert ist, sodass ein doppeltes Laden auf derselben Seite keinen Fehler auslöst.

* Daten werden als Properties übergeben (`comment`, `bodyHtml`, `reactions`, `viewer`, `options`).
* Aktionen kommen als `threads-*`-Events heraus, etwa `threads-submit`, `threads-react`, `threads-reply`, `threads-edit` und `threads-delete`.
* `bodyHtml` wird als vertrauenswürdig behandelt: `threads-comment` rendert es als HTML ohne Bereinigung. Wenn du eigenes HTML übergibst, bereinige es vorher.

React 19 und neuer verwenden die Elemente direkt. React 18 und älter setzen alles als Attribute und können nicht auf Custom Events hören; verpacke jedes Element dort mit `@lit/react`:

```jsx
import React from 'react';
import { createComponent } from '@lit/react';
import { ThreadsReactions } from '@docmd/plugin-threads/components';

export const Reactions = createComponent({
  tagName: 'threads-reactions',
  elementClass: ThreadsReactions,
  react: React,
  events: { onReact: 'threads-react' },
});
```

Das Paket liefert keine eigenen Wrapper mit. Weitere Frameworks sind in der [Paket-README](https://github.com/docmd-io/docmd/blob/main/packages/plugins/threads/README.md#using-the-components-without-docmd) beschrieben. Als Mindestversionen der Browser gelten Chrome und Edge 114, Safari 17 sowie Firefox 125.

### Das Review-Panel

Auf einer Live-Seite besitzt das Threads-Panel zwei Tabs.

* **Threads** listet alle Threads der aktuellen Seite auf. Threads, deren markierter Text nicht mehr auf der Seite vorkommt, erscheinen in einer eigenen Gruppe **Orphaned** samt gespeichertem Zitat. Das Panel zeigt außerdem an, wie viele deiner eigenen Threads auf der gesamten Website ihren Anker verloren haben.
* **Reviews** listet jedes Review auf, die neuesten zuerst: Titel, Autor, Datum, ein Status-Badge (Published oder Discarded) und einen Link zu jedem Kommentar. Bei einem veröffentlichten Review erscheint **Discard**, sofern du es verwerfen darfst.

Unten im Panel zeigt der **Review-Bereich** die Anzahl deiner unveröffentlichten Kommentare, **Publish**, den Auto-/Collect-Button mit Countdown, **Discard** sowie die Felder für Titel und Zusammenfassung. Er läuft auch bei geschlossenem Panel weiter, sodass Auto-Publish pünktlich auslöst. Ist das Panel geschlossen, zeigt der Tab-Griff eine Markierung mit der Zahl deiner unveröffentlichten Kommentare.

Ein Link auf `<page>#thread-<id>` scrollt direkt zu diesem Thread und hebt ihn kurz hervor.

## Unter docmd serve

### Identität

`docmd` hat kein eigenes Login-System. Unter `docmd serve` ist die kommentierende Person diejenige, die dein authentifizierender Reverse Proxy über den in [`serve.actions.identityHeader`](../deployment/docmd-serve#plugin-actions-identity-behind-a-reverse-proxy) genannten Header übergibt. Die Seite fragt niemals nach einem Namen, und jeder Name oder Schlüssel, den der Client selbst sendet, wird ignoriert.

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

Der Header muss eine **stabile Benutzer-ID** liefern, keine E-Mail-Adresse. Verwende bei oauth2-proxy also `X-Auth-Request-User`, nicht `X-Auth-Request-Email`.

Die Identität wird zum Autoren-Schlüssel. Sie wird in dein Markdown (`by <key>`) und in `.threads/authors.json` geschrieben, und `authors.json` wird in jede Seite der Website eingebettet. Eine E-Mail-Adresse dort wäre für jeden Leser sichtbar und würde dauerhaft in deiner Git-Historie landen. Unter `docmd serve` wird eine Identität, die wie eine E-Mail-Adresse aussieht, daher bei jedem Schreibvorgang mit `threads/email-identity` abgelehnt. Lesezugriffe funktionieren weiterhin ohne Entwürfe, wie für anonyme Leser. Der Server protokolliert einmalig eine Warnung, ohne den Wert auszugeben.

Eine Anfrage ohne diesen Header darf Threads lesen, aber nicht schreiben: Schreibversuche werden mit `threads/no-identity` abgewiesen.

Anzeigenamen und Avatare stammen aus `.threads/authors.json`. Jede Person pflegt ihre Angaben selbst im Identitäts-Panel und kann nur den eigenen Eintrag ändern. Ohne Eintrag wird der Autoren-Schlüssel als Name angezeigt.

::: callout warning "Vertraue nur einem Header, den dein Proxy kontrolliert" icon:shield-alert
Siehe [Identität hinter einem Reverse Proxy](../deployment/docmd-serve#plugin-actions-identity-behind-a-reverse-proxy). Wenn Clients den Header selbst setzen können, kann jeder im Namen beliebiger anderer Personen kommentieren.
:::

### Berechtigungen

Unter `docmd serve` gilt:

* Ein Kommentar darf von seiner Autorin bzw. seinem Autor bearbeitet oder gelöscht werden. Ein Kommentar ohne Autoren-Schlüssel darf nur von einem Admin bearbeitet oder gelöscht werden.
* Ein Thread darf von der Person gelöscht werden, die alle veröffentlichten Kommentare darin verfasst hat.
* Das Löschen des Eröffnungskommentars eines Threads mit Antworten entfernt den gesamten Thread; daher darf das nur ein Admin tun.
* Das Erledigen eines Threads richtet sich nach `permissions.resolve`: `"anyone"` (Standard) erlaubt es allen identifizierten Kommentierenden, `"author"` nur dem Autor des Threads.
* Ein veröffentlichtes Review darf von seinem Autor verworfen werden.
* Admins, die über ihren Autoren-Schlüssel in `permissions.admins` eingetragen sind, dürfen alle genannten Aktionen bei beliebigen Kommentaren ausführen. Das Profil anderer Personen können sie nicht ändern.
* Deine eigenen Entwürfe darfst du jederzeit selbst ändern.

Eine abgelehnte Aktion liefert `threads/forbidden` zurück. Die Oberfläche blendet Schaltflächen aus, die du nicht nutzen darfst. Die Admin-Liste wird niemals an den Browser gesendet.

Unter `docmd dev` werden keine Berechtigungen durchgesetzt.

## Git-Sync

Mit der Option `git` wird unter `docmd serve` jedes veröffentlichte Review zu einem Commit, der auf einen Branch gepusht wird, und der Server pullt diesen Branch regelmäßig, um Änderungen anderer zu übernehmen. Unter `docmd dev` wird die Option ignoriert: Der Server protokolliert eine einzelne Hinweiszeile und führt keine Git-Befehle aus.

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "git": {
        "branch": "main"
      }
    }
  }
}
```

Starte den Server mit einem Token, das auf den Branch pushen darf:

```bash
DOCMD_THREADS_GIT_TOKEN=<token> npx @docmd/core serve
```

`docmd serve` verweigert den Start, wenn `git` konfiguriert ist und `DOCMD_THREADS_GIT_TOKEN` fehlt oder leer ist. Das Token wird über einen Credential Helper mit dem Benutzernamen `x-access-token` an Git übergeben. Es erscheint niemals in Befehlsargumenten, Remote-URLs, Dateien, Logzeilen oder Fehlermeldungen. Verwende ein HTTPS-Remote, da der Credential Helper ausschließlich HTTPS bedient.

### Was beim Veröffentlichen passiert

1. Holt den Branch ab (Fetch) und setzt den Checkout des Servers darauf zurück.
2. Schreibt das Review wie im Modus ohne Git in die Seiten.
3. Erstellt einen einzelnen Commit mit den geänderten Seiten und dem Review-Eintrag. Die kommentierende Person ist der Commit-Autor; `git.committer` ist der Committer.
4. Pusht den Commit auf den Branch.

Der Commit-Betreff besteht aus dem Review-Titel gefolgt von `git.skipDeployMarker` (standardmäßig `[skip ci]`), damit deine CI bei reinen Kommentar-Commits kein Deployment auslöst. Falls eine Zusammenfassung angegeben wurde, bildet sie den Commit-Body.

Das Verwerfen eines veröffentlichten Reviews erzeugt einen weiteren Commit, `revert(threads): discard review "<title>" [skip ci]`, mit der verwerfenden Person als Autor. Das Verwerfen deines eigenen offenen Reviews erzeugt keinen Commit.

Wird der Push abgelehnt, weil sich der Branch inzwischen weiterbewegt hat, führt der Server erneut ein Fetch aus, wendet das Review auf dem neuen Stand an und pusht erneut (insgesamt bis zu 3 Versuche). Schlägt auch das fehl, oder misslingt ein Fetch oder Commit, erhält die kommentierende Person `threads/push-failed`. Es bleibt nichts halbfertig zurück: Das Review bleibt mit all seinen Kommentaren offen und kann erneut veröffentlicht werden.

Bei aktivem Git-Sync wartet eine Änderung deines Anzeigenamens oder Avatars in deinem Journal und wird mit deiner nächsten Veröffentlichung übernommen. Eine reine Profiländerung zählt als eine unveröffentlichte Änderung und wird als `<name> updated their profile [skip ci]` committet.

### Änderungen anderer abholen

Alle `git.pullSeconds` Sekunden (standardmäßig 60) führt der Server ein Fetch für den Branch aus. Hat sich der Branch bewegt, setzt der Server seinen Checkout zurück und baut nur das Geänderte neu: Sind ausschließlich Markdown-Seiten bearbeitet worden, werden nur diese Seiten neu gebaut, sonst die gesamte Website. Ein fehlgeschlagener Pull oder Rebuild wird in einer Zeile protokolliert und beim nächsten Intervall erneut versucht. Entwurfs-Journale werden von Git ignoriert und überstehen den Reset.

::: callout warning "Der Server verwaltet seinen Checkout selbst" icon:git-branch
Jedes Veröffentlichen, Verwerfen und Pullen setzt den Checkout auf den Remote-Branch zurück. Bearbeite Dateien nicht direkt im Arbeitsverzeichnis des Servers, sondern committe und pushe Änderungen auf den Branch.
:::

### Startprüfung

Wegen dieses Resets verweigert `docmd serve` den Start (`threads/config`), wenn der lokale Checkout Änderungen enthält, die nicht auf dem Remote-Branch liegen:

* Änderungen an getrackten Dateien;
* ungetrackte Seiten, `.threads/authors.json` oder Review-Einträge im Dokumentationsverzeichnis;
* lokale Commits, die nicht auf dem Remote-Branch sind.

Die Fehlermeldung listet die betroffenen Dateien und Commits auf. Ignorierte Dateien und sonstige ungetrackte Dateien zählen nicht, und ein Checkout, der lediglich hinter dem Remote liegt, startet normal.

Wenn du diese Arbeit stattdessen behalten möchtest, starte den Server einmalig mit `DOCMD_THREADS_GIT_COMMIT_PENDING=1` (oder `true`). Der Server setzt die lokalen Commits sowie einen Commit für die aufgeführten Änderungen auf den Remote-Branch auf, pusht sie und verschiebt erst danach den Checkout. Schlägt das fehl (etwa durch einen Konflikt oder einen abgelehnten Push), bleibt der Checkout exakt unverändert und der Server startet nicht. Dafür ist Git 2.40 oder neuer erforderlich.

### E-Mail-Adresse des Commit-Autors

Standardmäßig lautet die E-Mail-Adresse des Commit-Autors `<author key>@threads.invalid`. Die Identität der kommentierenden Person wird niemals als E-Mail-Adresse verwendet.

Um die echte Adresse der kommentierenden Person zu verwenden, setze `git.authorEmailHeader` auf einen Header, den dein Proxy damit befüllt, zum Beispiel `X-Auth-Request-Email`. Der Header wird ausschließlich während der Erstellung dieses Commits ausgelesen, und nur unter `docmd serve`. Die Adresse gelangt ausschließlich in das Autor-Feld des Commits und sonst nirgendwohin: Sie wird in keiner Datei, Logzeile, Fehlermeldung oder Antwort gespeichert. Fehlt der Header oder enthält er keine gültige Adresse, greift der Fallback `@threads.invalid`.

Setze `authorEmailHeader` nur, wenn dein Proxy jede vom Client selbst gesendete Kopie dieses Headers entfernt.

### Limits

Zwei Grenzwerte schützen vor durchdrehenden Skripten oder Agents, die massenhaft Kommentare absetzen. Sie sind kein Moderationswerkzeug.

* `limits.maxCommentChars` (Standard `5000`): maximale Länge eines Kommentars in Zeichen (Unicode-Codepoints). Gilt für neue Threads, Antworten und Bearbeitungen. Längere Texte werden mit `threads/limit-chars` abgelehnt.
* `limits.commentsPerMinute` (Standard `10`): wie viele neue Threads und Antworten ein Autoren-Schlüssel innerhalb beliebiger 60 Sekunden hinzufügen darf. Der nächste Versuch wird mit `threads/rate-limited` abgelehnt. Bearbeitungen, Löschungen, Erledigungen, Reaktionen und Review-Aktionen werden nicht mitgezählt.

Ein abgelehnter Kommentar wird nicht gespeichert. Das Textfeld behält den eingegebenen Text und zeigt eine kurze Meldung an: „This comment is too long. Shorten it and try again.“ bzw. „You are commenting too fast. Wait a minute and try again.“

Die Zähler liegen im Arbeitsspeicher und werden beim Neustart des Servers zurückgesetzt. Beide Limits gelten unter `docmd dev` und `docmd serve`.

## Optionsreferenz

Alle Optionen liegen unter `plugins.threads`. Ein ungültiger Wert wird als `threads/config`-Fehler mit Angabe der jeweiligen Option gemeldet, und `docmd serve` startet nicht.

| Option | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `sidebar` | `boolean` | `false` | Zeigt Threads in einem eigenen Panel statt inline neben den Markierungen an. |
| `devOnly` | `boolean` | `true` | Lässt die Client-Assets in statischen Builds weg. Auf `false` setzen, um sie mitzubündeln. |
| `autoPublish` | `false` oder Objekt | `{ "seconds": 180, "startOn": true }` | `false` stellt die Website auf reinen Sammel-Modus um. |
| `autoPublish.seconds` | `number` | `180` | Sekunden nach der letzten Änderung, bis Entwürfe im Auto-Modus veröffentlicht werden. Muss positiv sein. |
| `autoPublish.startOn` | `boolean` | `true` | Ob neue Kommentierende im Auto-Modus starten. |
| `permissions.admins` | `string[]` | `[]` | Autoren-Schlüssel, die unter `docmd serve` beliebige Kommentare und Reviews ändern und verwerfen dürfen. |
| `permissions.resolve` | `"anyone"` oder `"author"` | `"anyone"` | Wer unter `docmd serve` einen Thread als erledigt markieren darf. |
| `limits.maxCommentChars` | `integer` | `5000` | Maximale Länge eines Kommentartextes in Zeichen. Muss positiv sein. |
| `limits.commentsPerMinute` | `integer` | `10` | Neue Threads und Antworten pro Autoren-Schlüssel und Minute. Muss positiv sein. |
| `reactions.emoji` | `string[]` | Die acht von GitHub: 👍 👎 😄 🎉 😕 ❤️ 🚀 👀 | Die Schnellauswahl: 1 bis 20 verschiedene einzelne Emojis. Siehe [Reaktionen](#reactions). |
| `reactions.restricted` | `boolean` | `false` | `true` bietet nur die aufgelisteten Emojis an und lehnt alle anderen ab. `false` fügt einen **+**-Emoji-Picker für beliebige Emojis hinzu. |
| `profileUrl` | `string` oder `null` | `null` | Absolute `http`- oder `https`-URL mit `{id}`, auf die Namen verlinken. Siehe [Profillinks](#profile-links). |
| `git` | Objekt oder `null` | `null` | [Git-Sync](#git-sync), nur unter `docmd serve`. Deaktiviert, wenn nicht gesetzt oder `null`. |
| `git.branch` | `string` | keiner (erforderlich) | Branch, auf den committet und von dem gepullt wird. |
| `git.remote` | `string` | `"origin"` | Remote für Fetch und Push. |
| `git.skipDeployMarker` | `string` | `"[skip ci]"` | Wird an jeden Commit-Betreff angehängt. |
| `git.pullSeconds` | `number` | `60` | Sekunden zwischen zwei Pulls. Muss positiv sein. |
| `git.authorEmailHeader` | `string` | keiner | Request-Header mit der E-Mail-Adresse der kommentierenden Person für den Commit-Autor. Darf nicht `cookie` oder `set-cookie` sein. |
| `git.committer.name` | `string` | `"docmd threads"` | Name des Committers. |
| `git.committer.email` | `string` | `"threads@docmd.invalid"` | E-Mail-Adresse des Committers. |

`git.branch` und `git.remote` dürfen nicht mit `-` beginnen.

| Umgebungsvariable | Beschreibung |
| :--- | :--- |
| `DOCMD_THREADS_GIT_TOKEN` | Token für Fetch und Push. Erforderlich, wenn `git` unter `docmd serve` konfiguriert ist. |
| `DOCMD_THREADS_GIT_COMMIT_PENDING` | `1` oder `true`: Committet und pusht beim Start die im Checkout gefundenen Änderungen, statt den Start zu verweigern. Jeder andere nicht-leere Wert führt zu einem Fehler. |

### Vollständiges Konfigurationsbeispiel

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  },
  "plugins": {
    "threads": {
      "sidebar": true,
      "autoPublish": { "seconds": 180, "startOn": true },
      "permissions": {
        "admins": ["alice"],
        "resolve": "author"
      },
      "limits": { "maxCommentChars": 5000, "commentsPerMinute": 10 },
      "git": {
        "branch": "main",
        "remote": "origin",
        "skipDeployMarker": "[skip ci]",
        "pullSeconds": 60,
        "authorEmailHeader": "x-auth-request-email",
        "committer": { "name": "docmd threads", "email": "threads@docmd.invalid" }
      }
    }
  }
}
```

```bash
DOCMD_THREADS_GIT_TOKEN=<token> npx @docmd/core serve
```

### Fehlercodes

Fehler, die an die Seite zurückgegeben werden, beginnen mit `threads/<code>: `.

| Code | Wann er auftritt |
| :--- | :--- |
| `threads/config` | Eine Option hat einen ungültigen Wert; `git` ist ohne `DOCMD_THREADS_GIT_TOKEN` gesetzt; oder die [Startprüfung](#git-sync-startup-check) hat Änderungen gefunden, die nicht auf dem Remote-Branch liegen. |
| `threads/no-identity` | Ein Schreibzugriff unter `docmd serve` traf ohne Identitäts-Header ein. |
| `threads/email-identity` | Ein Schreibzugriff unter `docmd serve` enthielt eine Identität, die wie eine E-Mail-Adresse aussieht. Richte `serve.actions.identityHeader` auf einen Benutzer-ID-Header aus. |
| `threads/forbidden` | Die kommentierende Person hat für diese Aktion keine Berechtigung. Siehe [Berechtigungen](#under-docmd-serve-permissions). |
| `threads/not-found` | Der Thread oder Kommentar existiert nicht. |
| `threads/invalid` | In der Anfrage fehlt ein Feld oder ein Wert ist ungültig. |
| `threads/empty-review` | Publish wurde aufgerufen, obwohl es nichts zu veröffentlichen gibt. |
| `threads/push-failed` | Git-Sync konnte nicht fetchen, committen oder pushen. Das Review bleibt unverändert und kann erneut veröffentlicht werden. |
| `threads/limit-chars` | Der Kommentar überschreitet `limits.maxCommentChars`. |
| `threads/reaction-not-allowed` | Das Emoji steht nicht in `reactions.emoji` und `reactions.restricted` ist `true`. |
| `threads/rate-limited` | Die Autorin bzw. der Autor hat in der letzten Minute mehr als `limits.commentsPerMinute` Threads und Antworten erstellt. |

### Vom Plugin erzeugte Dateien

Alle liegen im Dokumentations-Quellordner unter `.threads/`:

| Pfad | Inhalt | In Git |
| :--- | :--- | :--- |
| `.threads/drafts/` | Ein Entwurfs-Journal pro kommentierender Person. | Nein: der Ordner bringt seine eigene `.gitignore` mit. |
| `.threads/reviews/<id>.json` | Ein Datensatz pro veröffentlichtem Review: Autor, Titel, Zusammenfassung, Zeitstempel und Änderungen, damit es aufgelistet und verworfen werden kann. | Ja |
| `.threads/authors.json` | Anzeigename, Avatar und [Profillink-Einstellung](#the-profile-link-setting) pro Autoren-Schlüssel. Wird in jede Seite eingebettet. | Ja |

```json ".threads/authors.json"
{
  "alice": {
    "name": "Alice",
    "avatarUrl": "https://example.com/avatars/alice.png"
  }
}
```

## Actions-API

Die Seite kommuniziert über diese [Plugin-Aktionen](../development/building-plugins) mit dem Server, aufrufbar über `docmd.call()`:

| Aktion | Beschreibung |
| :--- | :--- |
| `threads:get-threads` | Veröffentlichte Threads einer Seite plus eigene Entwürfe der aufrufenden Person. Verwaiste Threads sind markiert. |
| `threads:add-thread` | Neuen Thread samt erstem Kommentar als Entwurf anlegen. |
| `threads:add-comment` | Antwort als Entwurf anlegen. |
| `threads:edit-comment` | Bearbeitung eines Kommentars als Entwurf anlegen. |
| `threads:delete-comment` | Löschung eines Kommentars als Entwurf vormerken. |
| `threads:delete-thread` | Löschung eines Threads samt Markierung als Entwurf vormerken. |
| `threads:resolve-thread` | Erledigen oder Wiederöffnen als Entwurf vormerken. |
| `threads:toggle-reaction` | Hinzufügen oder Entfernen einer Reaktion als Entwurf vormerken. |
| `threads:whoami` | Identität und Entwurfs-Journal der aufrufenden Person abrufen. |
| `threads:set-mode` | Modus zwischen `auto` und `collect` umschalten. |
| `threads:update-review` | Titel und Zusammenfassung des offenen Reviews setzen. |
| `threads:publish-review` | Eigene Entwürfe gesammelt als ein Review veröffentlichen. |
| `threads:discard-review` | Eigenes offenes Review oder ein veröffentlichtes Review verwerfen. |
| `threads:list-reviews` | Alle Reviews auflisten, neueste zuerst. |
| `threads:get-authors` | Inhalt von `authors.json` abrufen. |
| `threads:upsert-author` | Eigenen Anzeigenamen, Avatar und die Profillink-Einstellung speichern. |
