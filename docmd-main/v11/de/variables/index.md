---
title: "Variablen & Runtime"
description: "Interpoliere Build-Zeit-Variablen aus Website, Konfiguration, Git und Umgebung gemeinsam mit reaktiver clientseitiger Benutzerpersonalisierung in docmd-Markdown-Dateien."
---

Füge mit `{{ variable }}`-Ausdrücken in `docmd` dynamische Werte in Markdown, Codeblöcke, Banner und Footer ein. Build-Zeit-Variablen lösen Website-Metadaten, Konfigurationsschlüssel, Git-Commits und freigegebene Umgebungsvariablen bereits beim Kompilieren auf, während `{{ user.* }}`-Variablen dynamisch im Browser ohne erneuten Build aktualisiert werden.

![Illustration zu Variablen und Runtime-Interpolation](/assets/images/docs/variables-runtime.webp){.size-large .align-centre}

Statt Firmennamen, API-URLs, Release-Jahre oder Versionsnummern in Dutzenden Markdown-Dateien fest einzutragen, kannst du dynamische Variablen über saubere Template-Ausdrücke referenzieren.

```markdown
Willkommen in der Dokumentation zu **\{{ site.title }}** v\{{ docmd.version }}!
Aktuelles Copyright: © \{{ docmd.buildYear }}.
```

::: callout info "Live ausgewertete Variablen in diesem Build" icon:sparkles
Die folgenden Werte wurden vom `docmd`-Compiler live während dieses Dokumentations-Builds aufgelöst:
- **Website-Titel:** {{ site.title }}
- **Compiler-Version:** v{{ docmd.version }}
- **Build-Jahr:** © {{ docmd.buildYear }}
- **Aktueller Git-Branch:** {{ docmd.gitBranch || "main" }}
- **Aktueller Git-Commit:** {{ docmd.gitCommit || "HEAD" }}
- **Aktueller Seiten-Slug:** `{{ page.slug }}`
:::

## Template-Syntax

Die Variablen-Engine verwendet doppelt geschweifte Klammern:

```markdown
\{{ variableName }}
```

### Standardwerte (Fallbacks)

Falls eine Variable nicht immer definiert ist (etwa in lokalen Vorschau-Umgebungen oder bei optionalen Einstellungen), gib mit dem Operator `||` einen Fallback-Wert an:

```markdown
Verbinde dich mit unserem Server unter `\{{ server.endpoint || "https://api.example.com" }}`.
Willkommen zurück, \{{ user.name || 'Gast' }}!
Gebaut für Version \{{ targetVersion || 2.0 }}.
```

Der Fallback kann sein:
* String in einfachen Anführungszeichen: `'example'`
* String in doppelten Anführungszeichen: `"example"`
* Zahl: `42` oder `2.0`
* Bezeichner: `default`

### Tolerant gegenüber Leerzeichen

Ausdrücke erlauben beliebige Leerzeichen rund um Variablennamen und Fallback-Operatoren:

```markdown
\{{   myVar   }}
\{{ env.PORT || "8080" }}
```

## Markdown-Syntax vs. JavaScript-API-Zuordnung

Jede in deinen Markdown-Templates verfügbare Variable entspricht direkt dem clientseitigen JavaScript-SDK (`window.docmd.var.get()`):

| Variablentyp | Markdown-Template | Client-JavaScript-API | Namespace-Regel |
| :--- | :--- | :--- | :--- |
| **Benutzer- / Projektvariable** | `\{{ apiEndpoint }}` | `window.docmd.var.get("apiEndpoint")` | In `docmd.config.json` oder im Frontmatter definiert. Kein `docmd.`-Präfix. |
| **Verschachtelte Benutzervariable** | `\{{ cloud.apiEndpoint }}` | `window.docmd.var.get("cloud.apiEndpoint")` | Verschachteltes JSON-Objekt in der Konfiguration. Zugriff per Punktnotation. |
| **Engine-Compiler-Version** | `\{{ docmd.version }}` | `window.docmd.var.get("docmd.version")` | Reservierter `docmd.`-Namespace für Compiler-Metadaten. |
| **Engine-Build-Jahr** | `\{{ docmd.buildYear }}` | `window.docmd.var.get("docmd.buildYear")` | Reservierter `docmd.`-Namespace. |
| **Git-Metadaten** | `\{{ docmd.gitCommit }}` | `window.docmd.var.get("docmd.gitCommit")` | Reservierter `docmd.`- oder `git.`-Namespace. |
| **Website-Metadaten** | `\{{ site.title }}` | `window.docmd.var.get("site.title")` | Reservierter `site.`-Namespace aus der Projektkonfiguration. |
| **Dynamische Benutzersitzung** | `\{{ user.apiKey }}` | `window.docmd.var.get("user.apiKey")` | Mit `user.` vorangestellt oder unter `dynamic` deklariert. Reaktiv im DOM. |

::: callout info "Namespace-Standard: Warum nicht `{{ docmd.apiEndpoint }}`?" icon:shield-alert
* Der `docmd.`-Namespace (`docmd.version`, `docmd.buildYear`, `docmd.gitCommit` usw.) ist **streng für interne Compiler-Metadaten von `docmd` reserviert**.
* Benutzerdefinierte Variablen (aus `docmd.config.json` oder Seiten-Frontmatter) sollten **niemals** mit `docmd.` beginnen. Wenn du `"apiEndpoint": "https://api.example.com"` definierst, schreibe `{{ apiEndpoint }}` in Markdown und rufe den Wert in JavaScript mit `window.docmd.var.get("apiEndpoint")` ab.
:::

## Lebenszyklus von Variablen: Build-Zeit vs. Laufzeit

`docmd` trennt den Lebenszyklus von Variablen sauber in zwei Phasen:

::: mermaid title:"Pipeline zur Variablenauflösung" icon:workflow align:center zoom:true
graph TD
    subgraph Source["1. Eingaben & Definitionen"]
        B1["docmd.config.json<br/><code>variables</code>-Block"]
        B2["Git & Umgebung<br/><code>env.*</code>, <code>DOCMD_VAR_*</code>, Git-Root"]
        B3["Integrierte Metadaten<br/><code>version</code>, <code>buildYear</code>, <code>page.slug</code>"]
    end

    subgraph Compiler["2. Statische Auflösung zur Build-Zeit"]
        Source --> VReg["VariableRegistry (@docmd/parser)"]
        VReg --> Interp["Markdown- & Konfig-Interpolator"]
        Interp --> HTML["Statisches HTML (kein JS-Overhead)"]
        Interp --> Markers["Dynamische Marker &lt;span data-docmd-var&gt;"]
    end

    subgraph Runtime["3. Reaktive Client-Runtime"]
        Markers --> DRuntime["docmd-runtime.js (window.docmd)"]
        DRuntime --> DOM["Live-Rehydrierung & Code-Snippets"]
        DRuntime --> Events["Frame-übergreifendes postMessage & Events"]
    end
::: /mermaid

::: grids
    ::: grid
        ::: card "Statische Build-Zeit-Variablen" icon:cpu
        Statische Variablen werden während `docmd build` direkt in HTML kompiliert. Sie verursachen null clientseitige JavaScript-Ausführung, null Netzwerkanfragen und keinen Cumulative Layout Shift (CLS).
        :::
    :::
    ::: grid
        ::: card "Reaktive Client-Variablen" icon:sparkles
        Dynamische Sitzungsvariablen (wie API-Schlüssel und Benutzernamen) werden von `docmd-runtime.js` live aktualisiert. Ändert sich ein Wert per JavaScript oder Benutzereingabe, reagieren alle passenden Stellen auf der Seite sofort.
        :::
    :::
::: /grids

### Statische Build-Zeit-Variablen

Variablen, die während `docmd build` aufgelöst werden, landen direkt im statischen HTML. Für diese Werte entsteht keinerlei clientseitiger JavaScript-Overhead oder Layout-Verschiebung.

### Reaktive dynamische Variablen

Variablen, die als dynamisch markiert sind oder Benutzer-Sitzungsattribute enthalten (wie `user.name` oder `user.apiKey`), werden in unauffällige DOM-Marker eingebettet:

```html
<span data-docmd-var="user.name" class="docmd-var">Gast</span>
```

Zur Laufzeit befüllt und synchronisiert `docmd-runtime.js` diese Werte automatisch über die gesamte Seite, in Code-Snippets und bei SPA-Seitenwechseln ohne Neuladen.

## Architektur: Trennung von Engine und UI

Für maximale Geschwindigkeit und Stabilität zieht `docmd` eine klare Grenze zwischen UI-Darstellung und der Headless-Runtime:

* **`docmd-runtime.js`**: Headless-Dynamic-Engine, die in jedem Template (`default`, `summer` usw.) geladen wird. Sie verwaltet Variablen-Registries, Abonnements, Client-Storage und fensterübergreifende Events, greift aber niemals in DOM-Animationen oder Styling ein.
* **`docmd-main.js`**: Das UI-Skript für Theme-Umschalter, mobile Menüs, SPA-Navigation und DOM-Interaktionen. Nach jedem SPA-Seitenwechsel ruft es `window.docmd.sync()` auf, damit dynamische Variablen stets aktuell bleiben.

::: callout tip "Universelle Kompatibilität" icon:check-circle
Da `docmd-runtime.js` in jedem Template enthalten ist, erben auch jedes eigene Theme und jedes Drittanbieter-Layout-Plugin automatisch die volle Unterstützung für Variablen und dynamische Personalisierung.
:::

## Nächste Schritte

Entdecke den vollständigen Leitfaden zu allen Variablenthemen:

::: grids
    ::: grid
        ::: card "Integrierte Variablen" icon:terminal
        Integrierte Systemvariablen für Build-Jahre, Daten, Versionen und Git-Metadaten.
        [Leitfaden lesen](./built-in-variables.md)
        :::
    :::
    ::: grid
        ::: card "Konfigurations- & eigene Variablen" icon:settings
        Variablen in `docmd.config.json` deklarieren und in Footer, Bannern und Dokumenten verwenden.
        [Leitfaden lesen](./config-variables.md)
        :::
    :::
::: /grids

::: grids
    ::: grid
        ::: card "Umgebungsvariablen" icon:server
        CI/CD-Umgebungsvariablen und automatische Hochstufung über `DOCMD_VAR_*`.
        [Leitfaden lesen](./environment-variables.md)
        :::
    :::
    ::: grid
        ::: card "Client-Runtime & Personalisierung" icon:sparkles
        Clientseitiges Runtime-SDK (`window.docmd`), reaktive Sitzungen und interaktive Codeblöcke.
        [Leitfaden lesen](./runtime-personalisation.md)
        :::
    :::
::: /grids
