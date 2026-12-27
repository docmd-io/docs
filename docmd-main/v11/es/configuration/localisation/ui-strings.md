---
title: "Cadenas de interfaz y localización SEO"
description: "Personaliza las cadenas de la interfaz del sistema por idioma y comprende las etiquetas meta hreflang automáticas para SEO en docmd."
---

`docmd` incluye **13 idiomas de interfaz integrados** que traducen etiquetas del sistema (marcadores de búsqueda, botones de navegación, selector de tema, barra de TOC y acciones de página) así como cadenas de los plugins oficiales (`ai`, `git`, `search` y `threads`).

Para cualquier otro idioma o redacción personalizada, `docmd` recurre limpiamente al inglés y permite sobrescribir cualquier cadena por idioma.

## Idiomas de interfaz integrados (13)

| ID de idioma | Idioma | Dirección | Cobertura integrada |
| :--- | :--- | :--- | :--- |
| `ar` | العربية (Árabe) | `rtl` | Interfaz + plugins oficiales |
| `de` | Deutsch (Alemán) | `ltr` | Interfaz + plugins oficiales |
| `en` | English (Inglés) | `ltr` | Interfaz + plugins oficiales (respaldo) |
| `es` | Español | `ltr` | Interfaz + plugins oficiales |
| `fr` | Français (Francés) | `ltr` | Interfaz + plugins oficiales |
| `hi` | हिन्दी (Hindi) | `ltr` | Interfaz + plugins oficiales |
| `ja` | 日本語 (Japonés) | `ltr` | Interfaz + plugins oficiales |
| `ko` | 한국어 (Coreano) | `ltr` | Interfaz + plugins oficiales |
| `pt-BR` | Português do Brasil (Portugués brasileño) | `ltr` | Interfaz + plugins oficiales |
| `ru` | Русский (Ruso) | `ltr` | Interfaz + plugins oficiales |
| `tr` | Türkçe (Turco) | `ltr` | Interfaz + plugins oficiales |
| `zh` | 简体中文 (Chino simplificado) | `ltr` | Interfaz + plugins oficiales |
| `zh-TW` | 繁體中文 (Chino tradicional) | `ltr` | Interfaz + plugins oficiales |

¿Quieres añadir otro idioma? Abre un pull request agregando `<locale>.json` en `packages/ui/translations/` (y opcionalmente en las carpetas `i18n/` de los plugins).

## Personalización de cadenas de interfaz

Define etiquetas personalizadas en el objeto `translations` de cualquier idioma configurado:

```json "docmd.config.json"
{
  "i18n": {
    "default": "en",
    "locales": [
      { "id": "en", "label": "English" },
      {
        "id": "ar",
        "label": "العربية",
        "dir": "rtl",
        "translations": {
          "onThisPage": "في هذه الصفحة",
          "previous": "السابق",
          "next": "التالي",
          "search": "بحث",
          "toggleTheme": "تبديل المظهر",
          "editThisPage": "تعديل هذه الصفحة",
          "selectLanguage": "اختر اللغة",
          "selectVersion": "اختر الإصدار",
          "fallbackMessage": "هذه الصفحة غير متاحة بعد باللغة {active}. عرض اللغة الافتراضية ({default})."
        }
      }
    ]
  }
}
```

La resolución de traducciones sigue un orden de prioridad estricto: **valores por defecto del sistema : cadenas de plugins : sobrescrituras de configuración**. La configuración del usuario siempre tiene la máxima prioridad.

## Claves de traducción disponibles

El conjunto completo de idiomas admitidos y claves de traducción del sistema está disponible directamente en el repositorio fuente principal:

**[Ver las traducciones fuente en GitHub](external:https://github.com/docmd-io/docmd/tree/main/packages/ui/translations)**

La cadena `fallbackMessage` admite los marcadores `{active}` y `{default}`, que se sustituyen dinámicamente en tiempo de compilación por las etiquetas de los idiomas activos.

## Etiquetas SEO `hreflang` automáticas

Cuando i18n está habilitado, `docmd` genera automáticamente etiquetas `<link rel="alternate" hreflang="...">` para cada página en todos los idiomas configurados. Al idioma predeterminado se le asigna la etiqueta de respaldo `x-default`:

```html
<!-- Inyectado automáticamente en la cabecera de los documentos HTML -->
<link rel="alternate" hreflang="en" href="/">
<link rel="alternate" hreflang="x-default" href="/">
<link rel="alternate" hreflang="hi" href="/hi/">
<link rel="alternate" hreflang="zh" href="/zh/">
```

No hace falta ninguna configuración manual; el motor inyecta estas etiquetas automáticamente en todas las páginas estáticas generadas.

::: callout info "Páginas HTML personalizadas" icon:info
El sistema de traducción de cadenas de interfaz se aplica a páginas de documentación con plantilla. Para páginas HTML a medida que usen `layout: blank`, utiliza la [internacionalización por reemplazo de cadenas](../../layouts/blank.md#string-replacement-i18n-for-custom-html).
:::
