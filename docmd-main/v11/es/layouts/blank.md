---
title: "Páginas en blanco (sin estilos)"
description: "Renderiza páginas HTML y CSS personalizadas sin elementos de interfaz predeterminados usando layout: blank, activación granular de componentes y reemplazo de cadenas con data-i18n."
type: guide
---

Usa `layout: blank` (alias `raw`, `none`, `no-style` o el legado `noStyle: true`) para eliminar toda la interfaz predeterminada de `docmd` (barra lateral, cabecera, pie de página y CSS de la plantilla). `docmd` sigue compilando Markdown, ejecutando plugins, inyectando etiquetas meta de SEO y generando un documento HTML limpio donde controlas el 100 % del marcado y los estilos.

## Uso básico

```markdown
---
title: "Presentación personalizada"
layout: blank
---

<main style="max-width: 960px; margin: 4rem auto; font-family: system-ui;">
  <h1>Creado con docmd</h1>
  <p>Cero CSS de plantilla, control total del marcado.</p>
</main>
```

## Activación selectiva de componentes

Parte de un lienzo en blanco y vuelve a activar de forma selectiva los elementos esenciales de `docmd` mediante `components:` en el frontmatter:

| Componente | Valor por defecto | Descripción |
| :--- | :---: | :--- |
| `meta` | `true` | Inyecta `<title>`, etiquetas meta de SEO y tarjetas OpenGraph / Twitter. |
| `favicon` | `true` | Inyecta el enlace al favicon del sitio. |
| `css` | `false` | Carga `docmd-main.css` (necesario si usas estilos integrados de cuadrículas o contenedores). |
| `theme` | `false` | Inyecta las variables de la paleta activa y las reglas de apariencia clara/oscura. |
| `highlight` | `false` | Carga las hojas de estilo de resaltado de sintaxis para bloques de código. |
| `menubar` | `false` | Renderiza la barra de navegación superior configurada. |
| `sidebar` | `false` | Renderiza la barra lateral de navegación de la documentación. |
| `footer` | `false` | Renderiza el pie de página configurado del sitio. |
| `scripts` | `false` | Carga los scripts de contenedores interactivos y el entorno de ejecución del cliente. |
| `spa` | `false` | Activa la navegación SPA (requiere `scripts: true`). |

```yaml
---
title: "Página de inicio componible"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

## Internacionalización por reemplazo de cadenas en HTML personalizado

Cuando [Localización](../configuration/localisation/index.md) está configurada con `stringMode: true`, `docmd` puede traducir HTML personalizado dentro de páginas `layout: blank` mediante atributos `data-i18n` y diccionarios JSON en `assets/i18n/<locale>.json`.

### Configuración

1. Crea un diccionario JSON plano por idioma en `assets/i18n/`:

```json "assets/i18n/en.json"
{
  "hero.title": "Markdown to Production Docs",
  "hero.subtitle": "One source, one command.",
  "cta.start": "Get Started"
}
```

2. Añade atributos `data-i18n` a los elementos HTML:

```html
<h1 data-i18n="hero.title">Markdown to Production Docs</h1>
<p data-i18n="hero.subtitle">One source, one command.</p>
<input data-i18n-placeholder="search.hint" placeholder="Search...">
<p data-i18n-html="hero.note">Static HTML. <br>Fast SPA navigation.</p>
```

- **`data-i18n="key"`**: reemplaza `textContent`
- **`data-i18n-{attr}="key"`**: traduce atributos como `placeholder`, `title` o `aria-label`
- **`data-i18n-html="key"`**: reemplaza el HTML interno

### En tiempo de compilación frente a cambio dinámico en la misma página

- **En tiempo de compilación (`i18n.stringMode: true`)**: resuelve todos los atributos `data-i18n` durante la compilación en archivos HTML estáticos `/{locale}/` para los motores de búsqueda.
- **Cambio dinámico en el lugar (`i18n.inPlace: true`)**: carga `docmd-i18n-strings.js` para intercambiar cadenas al vuelo sin cambiar de URL mediante `window.DOCMD_I18N_STRINGS.switchLocale("de")`, disparando el evento DOM `docmd:i18n-applied` al finalizar.

::: callout info "Compatibilidad con versiones anteriores" icon:info
Las páginas existentes que utilizan `noStyle: true` se asignan directamente a `layout: blank` y siguen funcionando sin cambios.
:::

## Relacionado

::: grids
    ::: grid
        ::: tile "Configuración de localización" url:"../configuration/localisation/index.md" icon:"languages" description:"Configura el enrutamiento multiidioma, los respaldos y el modo de cadenas." /:::
    :::
    ::: grid
        ::: tile "Diseño de página de inicio" url:"./landing.md" icon:"layout-dashboard" description:"Mantén la cabecera y el pie de página de tu plantilla en una página de ancho completo." /:::
    :::
:::
