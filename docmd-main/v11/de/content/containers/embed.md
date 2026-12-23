---
title: "URL-Einbettungen"
description: "Bette YouTube, Vimeo, Figma, CodePen, Gists und Social-Media-Inhalte sauber über den integrierten embed-lite-Parser ein."
type: container
---

Der Container `embed` wandelt unterstützte externe URLs in responsive, verzögerungsfreie Einbettungen um, die auf [`embed-lite`](/embed-lite/) basieren. Nicht erkannte URLs werden sauber als gestalteter Link-Button dargestellt, ohne den Build abzubrechen.

## Live-Vorschau

::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::

## Syntax

`embed` ist ein selbstschließender, einzeiliger Container mit kanonischer `/:::`-Syntax:

```markdown
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: embed url:"https://www.figma.com/file/..." /:::
```

## Optionen und Attribute

| Attribut | Typ | Beschreibung |
| :--- | :--- | :--- |
| Positionale URL / `url:"..."` | `string` | Absolute URL der Medienressource (`link:"..."` wird ebenfalls akzeptiert). |
| Unterstützte Anbieter | Integriert | Erkennt automatisch YouTube, Vimeo, TikTok, X, Figma, GitHub Gists, CodePen, Spotify und weitere Anbieter über `embed-lite`. |
| Fallback-Verhalten | Automatisch | Nicht erkannte URLs werden sicher als formatierte Link-Buttons ausgegeben. |

## Beispiele

### Fallback-Link-Button

```markdown
::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::
```

::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::

## Weiterführend

::: grids
    ::: grid
        ::: tile "embed-lite-Bibliothek" url:"/embed-lite/" icon:"package" description:"Sieh dir die vollständige Liste unterstützter Anbieter und die API für eigene Embedder an." /:::
    :::
    ::: grid
        ::: tile "Sicherheit & Iframe-Sandboxing" url:"../../configuration/security.md" icon:"shield" description:"Schränke erlaubte Iframe-Hosts mit security.allowedIframeHosts ein." /:::
    :::
:::
