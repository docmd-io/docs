---
title: "Templates"
description: "Wie docmd-Templates funktionieren, wie die Auflösungs-Priorität greift, welche Layout-Slots es gibt und wo du die offiziellen Template-Dokumentationen findest."
---

In `docmd` steuern **Templates** die HTML-Layout-Architektur (Header, Sidebar, Inhaltsverzeichnis, Footer, Navigation und Slots) als eigenständige Pakete. Jedes Template deklariert seine eigenen Farbpaletten, Typografie-Voreinstellungen und CSS-Tokens über seinen Plugin-Deskriptor.

![Illustration zur Template-Architektur](/assets/images/docs/templates-showcase.webp){.size-large .align-centre}

## Offizielle Templates

Jedes offizielle Template hat sein eigenes Dokumentationsprojekt in der Gruppe **Templates** im Projektumschalter:

::: grids
    ::: grid
        ::: card title:"Default-Template" icon:sparkles
        Direkt in `@docmd/ui` integriert. Modernes Layout mit kuratierten Farbpaletten, Typografie-Voreinstellungen und ganz ohne zusätzliche Pakete.

        ::: button "Default-Doku öffnen" /templates/default/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Classic-Template" icon:layout-template
        Als `@docmd/template-classic` bereitgestellt. Bewährtes Sidebar-Layout aus der Zeit vor 0.11.0 mit den Paletten Sky, Ruby und Retro.

        ::: button "Classic-Doku öffnen" /templates/classic/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Summer-Template" icon:sun
        Als `@docmd/template-summer` bereitgestellt. Helles Top-Bar-Layout mit zentrierter Suche und vier kuratierten warmen Farbschemata (`default`, `terracotta`, `lagoon`, `marigold`).

        ::: button "Summer-Doku öffnen" /templates/summer/ /:::
        ::: /card
    ::: /grid
::: /grids

## Ein Template auswählen

Setze den Top-Level-Schlüssel `template` in `docmd.config.json`. Das Template `default` funktioniert direkt ohne Installation; externe Templates installierst du über `docmd add`:

```bash
npx @docmd/core add template-classic
# oder
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

### Überschreibungen pro Seite & Bereich

Überschreibe Templates für bestimmte URL-Globs über `templates` in der Konfiguration oder pro Seite im Frontmatter:

```markdown
---
title: "Release-Historie"
template: "classic"
---
```

## Prioritätskette bei der Auflösung

| Priorität | Quelle | Beispiel |
| :--- | :--- | :--- |
| **1** | `frontmatter.template` | `template: "summer"` |
| **2** | `config.templates[glob]` | `"blog/*": "template-blog"` |
| **3** | `config.template` | `"template": "classic"` |
| **4** | `config.theme.template` *(Legacy-Alias)* | `"theme": { "template": "summer" }` |
| **5** | Integrierter Fallback | Default-Template aus `@docmd/ui` |

## Unterstützte Layout-Slots

Templates können jeden der 12 UI-Layout-Slots überschreiben und den Rest einfach von `@docmd/ui` erben:

| Slot | Standard-Partial-Pfad | Zweck |
| :--- | :--- | :--- |
| `layout` | `templates/layout.ejs` | Haupt-HTML-Dokumentrahmen |
| `404` | `templates/404.ejs` | Fehlerseite „Nicht gefunden“ |
| `toc` | `templates/toc.ejs` | Inhaltsverzeichnis-Sidebar |
| `navigation` | `templates/navigation.ejs` | Haupt-Navigationsbaum in der Sidebar |
| `footer` | `templates/partials/footer.ejs` | Website-Footer-Partial |
| `menubar` | `templates/partials/menubar.ejs` | Obere Menüleiste |
| `options-menu` | `templates/partials/options-menu.ejs` | Menü für Suche, Theme und Aktionen |
| `project-switcher` | `templates/partials/project-switcher.ejs` | Gruppierter Multi-Projekt-Workspace-Umschalter |
| `version-dropdown` | `templates/partials/version-dropdown.ejs` | Versionsauswahl-Dropdown |
| `language-switcher` | `templates/partials/language-switcher.ejs` | Sprachumschalter |
| `banner` | `templates/partials/banner.ejs` | Ankündigungsbanner |
| `cookie-consent` | `templates/partials/cookie-consent.ejs` | Cookie-Einwilligungsbanner |

::: callout info "Isolierung leerer Seiten" icon:info
Seiten mit `layout: blank` (oder dem älteren `noStyle: true`) umgehen aktive Templates vollständig und werden mit der minimalen `no-style.ejs`-Hülle gerendert.
:::

## Ladereihenfolge (Kaskade)

1. **Template-CSS**: `docmd-main.css` (Default) oder das Stylesheet des aktiven Templates (`classic.css`, `summer.css`).
2. **Paletten- & Schrift-CSS**: Ein einzelnes leichtgewichtiges Stylesheet über `PluginDescriptor.paletteCss`, das nur geladen wird, wenn eine vom Standard abweichende Palette oder Schrift aktiv ist.
3. **Eigenes CSS und JS**: `theme.customCss` und `customJs` werden immer zuletzt geladen.

## Weiterführende Ressourcen

- [Template-SDK](../api/templates.md): Ein eigenes Template-Paket mit eigenen Farbpaletten entwickeln und veröffentlichen.
- [Eigenes CSS & JS](custom-css-js.md): Eigenes CSS oder JS gezielt auf jedem Template ergänzen.
- [Heller & dunkler Modus](light-dark-mode.md): `theme.appearance` konfigurieren.
