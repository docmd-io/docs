---
title: "Asset-Verwaltung"
description: "Verwalte statisches CSS, JavaScript, Schriften und Bilder in docmd über assets/, public/ und gemeinsame Asset-Ordner in Multi-Projekt-Workspaces."
---

`docmd` nutzt für statische Assets eine „Mirror & Map“-Architektur. Dadurch stimmen lokale Dateipfade in der Entwicklung exakt mit der kompilierten Produktionsausgabe überein.

## Verzeichnisstruktur

Standardmäßig verarbeitet `docmd` ein `assets/`-Verzeichnis im Stammverzeichnis deines Projekts:

```bash
my-docs/
  ├── assets/          # Quell-Assets (Bilder, Schriften, CSS, JS)
  │   ├── css/
  │   ├── js/
  │   └── images/
  ├── docs/            # Markdown-Inhaltsdateien
  ├── docmd.config.json
  └── site/            # Kompilierte Produktionsausgabe (automatisch gespiegelt)
```

## Automatisches Spiegeln von Assets

Beim Ausführen von `npx @docmd/core build` oder `npx @docmd/core dev`:

1. **Spiegelungslogik**: Der gesamte Inhalt von `assets/` wird rekursiv nach `site/assets/` kopiert.
2. **Build-Stabilität**: Das Kopieren nutzt eine gehärtete, asynchrone Copy-Engine mit exponentiellen Wiederholungsversuchen, um Dateisystem-Sperrfehler auf macOS und SSD-Volumes zu vermeiden.
3. **Pfadreferenzen**: Verweise in Markdown und Konfigurationsdateien über **root-relative** Pfade auf Assets:
    ```markdown
    ![Architekturdiagramm](/assets/images/architecture.png)
    ```

## Integration von eigenem CSS & JS

Binde eigene Stylesheets oder Skripte über die Theme-Konfiguration in `docmd.config.json` auf allen Seiten ein:

```json "docmd.config.json"
{
  "theme": {
    "customCss": ["/assets/css/branding.css"],
    "customJs": ["/assets/js/analytics.js"]
  }
}
```

::: callout tip "Asset-Organisation für KI-Indexer" icon:lightbulb
* **Strukturierte Unterordner**: Halte `/css`, `/js` und `/images` sauber getrennt. Eine klare Ordnerstruktur hilft KI-Agents, relevante Styling-Assets sofort zu finden.
* **Aussagekräftige Dateinamen**: Ein Bildname wie `authentication-flow-diagram.png` liefert Such-Indexern und `llms.txt`-Crawlern deutlich mehr Kontext als ein generischer Name wie `image1.png`.
:::

## Public- und statische Root-Assets

Für statische Dateien, die direkt im Stammverzeichnis deiner Website statt unter `/assets/` liegen müssen (wie `robots.txt`, `CNAME`, `funding.json`, Favicons oder Domain-Manifeste), bietet `docmd` eine erstklassige Pipeline für **Public Root Assets**.

### Automatische Erkennung ohne Konfiguration

Lege einfach einen Ordner `public/` im Stammverzeichnis deines Projekts (oder in deinem `docs/`-Inhaltsordner) an:

```bash
my-docs/
  ├── public/                  # Statische Root-Assets (Zero-Config)
  │   ├── CNAME                # -> https://example.com/CNAME
  │   ├── robots.txt           # -> https://example.com/robots.txt
  │   ├── funding.json         # -> https://example.com/funding.json
  │   ├── .well-known/
  │   │   └── funding.json     # -> https://example.com/.well-known/funding.json
  │   └── work/
  │       └── fund.json        # -> https://example.com/work/fund.json
  ├── assets/                  # Web-Assets (gespiegelt nach /assets/)
  ├── docs/                    # Markdown-Dokumentation
  ├── docmd.config.json
  └── site/                    # Kompilierte Ausgabe
```

Alle Dateien und verschachtelten Verzeichnisse in `public/` werden automatisch direkt in das Ausgabe-Stammverzeichnis (`site/`) kopiert, wobei deine Ordnerstruktur vollständig erhalten bleibt.

### Eigene statische Pfade

Über die Eigenschaft `static` in `docmd.config.json` kannst du gezielt festlegen, welche Dateien oder Ordner ins Stammverzeichnis kopiert werden:

```json "docmd.config.json"
{
  "static": ["work", "funding.json", "CNAME"]
}
```

* **Ordnerhierarchie bleibt erhalten**: Wenn du ein Verzeichnis wie `"work"` angibst, landet es exakt unter `site/work/...` (z. B. ist `work/fund.json` unter `https://example.com/work/fund.json` erreichbar).
* **Einzelne oder mehrere Einträge**: Übergib einen einzelnen String oder ein Array aus Strings für Ordner oder einzelne Dateien.
* **Ausfallsicherer Build**: Existiert ein konfigurierter Ordner oder eine Datei nicht auf der Festplatte, gibt `docmd` eine Warnung aus (`[static] Configured path "..." does not exist, skipping.`) und schließt den Build sauber ab, ohne abzubrechen.
* **Deaktivieren**: Setze `"static": false`, um das Kopieren statischer Root-Assets vollständig abzuschalten.

### Live-Updates im Entwicklungsserver

Während der lokalen Entwicklung mit `docmd dev` überwacht der Entwicklungsserver automatisch `public/` sowie alle konfigurierten `static`-Verzeichnisse. Hinzugefügte, geänderte oder gelöschte Dateien lösen sofort einen Rebuild aus und aktualisieren den Browser.
