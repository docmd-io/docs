---
title: "Localización"
description: "Publica documentación multiidioma con enrutamiento por idioma primero, respaldo automático al idioma predeterminado, selectores compactos automáticos y modo de cadenas."
type: guide
---

Configura `i18n` en `docmd.config.json` para publicar documentación en varios idiomas. `docmd` sirve el idioma predeterminado en `/`, antepone prefijos `/{id}/` a los idiomas adicionales, traduce las cadenas de la interfaz del sistema y recurre automáticamente al idioma predeterminado siempre que una página aún no esté traducida.

## Configuración mínima

```json "docmd.config.json"
{
  "i18n": {
    "default": "en",
    "position": "sidebar-top",
    "locales": [
      { "id": "en", "label": "English" },
      { "id": "de", "label": "Deutsch" },
      { "id": "es", "label": "Español" },
      { "id": "zh", "label": "中文" }
    ]
  }
}
```

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `default` | `string` | Primer idioma | ID del idioma servido en `/`. Los demás idiomas se sirven en `/{id}/`. |
| `locales` | `Locale[]` | Obligatorio | Arreglo de definiciones de idioma (`id`, `label`, `dir`, `tag`, `translations`, `banners`, `layout`). |
| `position` | `string` | `"options-menu"` | Ubicación del selector: `"options-menu"`, `"sidebar-top"` o `"sidebar-bottom"`. |
| `stringMode` | `boolean` | `false` | Traduce páginas HTML personalizadas con `layout: blank` mediante atributos `data-i18n` y mapas JSON. |
| `inPlace` | `boolean` | `false` | Reemplaza cadenas `data-i18n` en el cliente sin cambiar de URL (ideal para SPAs o portales personalizados). |

### Campos de cada entrada de idioma

| Campo | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Obligatorio | Nombre de carpeta y prefijo de URL (por ejemplo, `en`, `de`, `fr-ca`). |
| `label` | `string` | Igual que `id` | Nombre visible mostrado en el selector de idioma. |
| `dir` | `"ltr" \| "rtl"` | Automático | Dirección del texto (detecta `rtl` automáticamente para `ar`, `he`, `fa`, `ur`, `dv`, `ps`, `yi`). |
| `tag` | `string \| object` | `undefined` | Insignia de estado opcional (por ejemplo, `"beta"` o `{ "text": "WIP", "color": "amber" }`). |
| `translations` | `object` | `{}` | Sobrescrituras personalizadas de cadenas de interfaz (consulta [Cadenas de interfaz y SEO](./ui-strings.md)). |

## Estructura de URL y versionado

Cuando se combina con [Versionado](../versioning.md), los prefijos de idioma van primero (`/{locale}/{version}/page`):

```text
/                       # Idioma predeterminado, versión actual
/getting-started/       # Página en el idioma predeterminado
/10/                    # Idioma predeterminado, versión anterior
/de/                    # Alemán, versión actual
/de/10/                 # Alemán, versión anterior
```

Al cambiar de idioma se conservan automáticamente la página activa y la versión actual.

## Idiomas faltantes y respaldos

Si un directorio de idioma declarado no existe en disco, `docmd` lo mantiene visible en el desplegable en estado deshabilitado para que los lectores nunca encuentren un error 404. Si falta una página concreta en un idioma secundario, `docmd` muestra de forma limpia la versión del idioma predeterminado acompañada de un aviso localizado.

## Ubicación del selector de idioma y modo compacto automático

| Posición | Comportamiento |
| :--- | :--- |
| `options-menu` *(por defecto)* | Icono compacto de traducción (`文A`) junto a los controles de búsqueda y tema. |
| `sidebar-top` | Desplegable en la parte superior de la barra lateral junto a los selectores de versión y proyecto. |
| `sidebar-bottom` | Desplegable anclado en la parte inferior de la barra lateral. |

Cuando `sidebar-top` aloja a la vez un selector de versión (con una insignia `tag`) y un selector de idioma en la misma fila, `docmd` compacta automáticamente el selector de idioma a su icono de traducción en cuanto el ancho horizontal se estrecha, desplegando la lista completa al hacer clic.

## Modo de cadenas para páginas HTML en blanco

El modo de directorios (carpetas Markdown separadas `en/`, `de/`, `zh/`) es el predeterminado para la prosa de documentación. Para páginas a medida con `layout: blank` escritas en HTML puro, activa `"stringMode": true` para traducir elementos marcados mediante atributos `data-i18n` y diccionarios `assets/i18n/{locale}.json`.

Consulta [Internacionalización por reemplazo de cadenas en páginas en blanco](../../layouts/blank.md#string-replacement-i18n-for-custom-html) para ver la sintaxis completa de `data-i18n` y los detalles de la API de cliente.

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenido traducido" url:"./translated-content.md" icon:"languages" description:"Estructura de carpetas, respaldos por archivo y navegación lateral traducida." /:::
    :::
    ::: grid
        ::: tile "Cadenas de interfaz y SEO" url:"./ui-strings.md" icon:"globe" description:"Sobrescribe las cadenas integradas de la interfaz y las etiquetas hreflang automáticas." /:::
    :::
    ::: grid
        ::: tile "Páginas en blanco (sin estilos)" url:"../../layouts/blank.md" icon:"file-code" description:"Usa reemplazo de cadenas data-i18n en páginas de inicio en HTML personalizado." /:::
    :::
:::
