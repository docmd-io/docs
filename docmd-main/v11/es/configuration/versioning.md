---
title: "Versionado"
description: "Publica varias versiones de documentación a la vez con cambio inteligente de rutas, insignias de estado y anulaciones de banners o diseño por versión."
type: guide
---

Configura `versions` en `docmd.config.json` para publicar varias versiones de tu documentación desde una sola compilación. La versión activa se compila en la raíz del sitio (`/`), las versiones anteriores o preliminares se compilan en `/{id}/` y, al cambiar de versión, los lectores permanecen en la misma ruta de página siempre que exista.

## Organización de directorios

::: filetree "Documentación versionada"
my-project/
  docs/ # Versión activa (current)
  docs-v1/ # Versión anterior
  **docmd.config.json**
:::

## Configuración mínima

```json "docmd.config.json"
{
  "versions": {
    "current": "v2",
    "position": "sidebar-top",
    "all": [
      { "id": "v2", "dir": "docs", "label": "v2.0", "tag": "latest" },
      { "id": "v1", "dir": "docs-v1", "label": "v1.x", "tag": { "text": "LTS", "color": "amber" } }
    ]
  }
}
```

## Referencia de opciones

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `versions.current` | `string` | `id` de la primera entrada | Versión compilada en `/` para el enrutamiento SEO canónico. |
| `versions.position` | `string` | `"sidebar-top"` | Ubicación del selector (`"sidebar-top"`, `"sidebar-bottom"` o `"header"` en Summer/Classic). |
| `versions.all` | `Version[]` | Obligatorio | Lista ordenada de definiciones de versión (alias `list`). |

### Campos de cada versión

| Campo | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Obligatorio | Identificador corto apto para URL (por ejemplo, `v2`, `11`, `beta`). |
| `dir` | `string` | `"docs-<id>"` | Ruta de la carpeta fuente de esta versión. |
| `label` | `string` | Igual que `id` | Etiqueta visible mostrada en el desplegable del selector. |
| `tag` | `string \| object` | `undefined` | Insignia de estado (`"beta"`, `"LTS"` o `{ "text": "beta", "color": "blue" }`; alias `badge`). |
| `navigation` | `NavItem[]` | `navigation.json` local | Sobrescritura opcional de la barra lateral para esa versión. |
| `banners` / `layout` | `object` | Valores raíz | Banner de aviso opcional por versión (como una alerta de versión antigua) o sobrescritura de diseño. |

## Comportamientos clave

- **Ruta raíz para SEO**: la versión `current` se sirve en `/`, mientras que las versiones no actuales se sirven en `/{id}/`.
- **Cambio de versión preservando la ruta**: cambiar de `/getting-started/` en `v2` a `v1` navega directamente a `/v1/getting-started/` si esa página existe.
- **Selectores compactos automáticos**: cuando un desplegable de versiones con insignia `tag` comparte fila con el selector de idioma en `sidebar-top`, el selector de idioma se compacta automáticamente a su icono de traducción cuando falta ancho horizontal.
- **Banners por versión**: añade `banners.top` a las versiones antiguas para avisar a los lectores de que consultan documentación archivada y enlazar directamente a `/`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Localización" url:"./localisation/index.md" icon:"languages" description:"Combina versionado con enrutamiento multiidioma (/{locale}/{version}/)." /:::
    :::
    ::: grid
        ::: tile "Banner del sitio" url:"./site-banner.md" icon:"megaphone" description:"Muestra avisos de versión desactualizada en lanzamientos archivados." /:::
    :::
:::
