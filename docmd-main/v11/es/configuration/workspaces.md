---
title: "Espacios de trabajo multiproyecto"
description: "Compila varios proyectos de documentación independientes, librerías y demos de plantillas en un único sitio unificado con recursos compartidos y selector de proyectos."
type: guide
---

Los espacios de trabajo compilan múltiples proyectos de documentación desde un mismo repositorio en una sola compilación consolidada en `site/`, bajo prefijos de URL distintos (por ejemplo `/`, `/sdk/`, `/cli/`). Cada proyecto hereda los valores predeterminados de la raíz y sobrescribe únicamente lo que necesita.

![Arquitectura de espacios de trabajo multiproyecto](/assets/images/blog/multi-repo-workspaces.webp){.size-large .align-centre}

## Estructura de directorios

::: filetree "Repositorio de espacio de trabajo"
my-docs/
  assets/ # Logotipos, CSS e imágenes compartidos heredados por todos los proyectos
  main-docs/
    docmd.config.json # Sobrescrituras del proyecto
    index.md
  sdk-docs/
    docmd.config.json
    index.md
  **docmd.config.json** # Manifiesto raíz del espacio de trabajo
  package.json
:::

## Configuración del espacio de trabajo

Declara los proyectos bajo la clave de nivel raíz `workspace` en tu `docmd.config.json` principal. Cualquier clave raíz (`template`, `theme`, `cloud`, `layout.banners`, `plugins`) funciona como valor por defecto para todos los proyectos:

```json "docmd.config.json"
{
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "prefix": "/", "src": "main-docs", "title": "Docs", "tag": "v0.11" }
      ],
      "Libraries": [
        { "prefix": "/sdk", "src": "sdk-docs", "title": "SDK Reference" }
      ],
      "Demos": [
        { "prefix": "/demo-dark", "src": "demos/dark", "title": "Dark Demo", "hidden": true }
      ]
    }
  },
  "template": "default",
  "theme": { "appearance": "system", "palette": "default" }
}
```

### Opciones del espacio de trabajo

| Propiedad | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `workspace.projects` | `object \| array` | Obligatorio | Mapa agrupado (`{ "Group": [...] }`), arreglo plano o `[{ group, items }]`. Exactamente un proyecto debe tener `prefix: "/"`. |
| `workspace.assets` | `string` | `"assets"` | Carpeta compartida de recursos heredada por cada proyecto. |
| `workspace.switcher.enabled` | `boolean` | `true` | Muestra el desplegable selector de proyectos cuando hay dos o más proyectos. |
| `workspace.switcher.position` | `string` | `"sidebar-top"` | Ubicación: `"sidebar-top"`, `"sidebar-bottom"`, `"options-menu"` o `"header"`. |
| `workspace.switcher.showPath` | `boolean` | `false` | Muestra los prefijos de ruta URL junto a los títulos en el selector (alias `showPrefix`). Por defecto solo muestra títulos limpios. |

### Campos de cada proyecto

| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :---: | :--- |
| `prefix` | `string` | Sí | Prefijo de ruta URL único (`"/"` para el proyecto raíz). |
| `src` | `string` | Sí | Carpeta relativa con el contenido del proyecto y su `docmd.config.json` opcional. |
| `title` | `string` | No | Título visible mostrado en el selector de proyectos. |
| `icon` | `string` | No | Nombre opcional de icono Lucide. |
| `tag` | `string \| object` | No | Insignia de estado (por ejemplo `"beta"` o `{ "text": "New", "color": "green" }`; alias `badge`). |
| `hidden` | `boolean` | No | Compila el proyecto con normalidad sin listarlo en el selector salvo cuando está activo. |

## Cascada de configuración

Los ajustes se resuelven en tres capas de menor a mayor prioridad:

1. **`docmd.config.json` raíz del espacio de trabajo**: valores predeterminados globales para todos los proyectos.
2. **`docmd.config.json` del subproyecto**: sobrescribe los valores raíz para ese proyecto.
3. **`navigation.json` del subproyecto**: siempre tiene prioridad para la barra lateral de ese proyecto.

## Recursos compartidos y flujo de compilación

Los archivos compartidos en la carpeta raíz `assets/` se copian en cada compilación; si un subproyecto tiene un archivo local en `assets/` con la misma ruta relativa, sobrescribe al archivo compartido.

::: code-group
```bash [Desarrollo]
npx @docmd/core dev
```
```bash [Compilación de producción]
npx @docmd/core build
```
:::

Durante `dev`, editar un archivo dispara una recompilación selectiva solo del proyecto afectado. Durante `build`, todos los proyectos se combinan en el directorio `out` raíz (`site/`).

## Restricciones

- Exactamente un proyecto debe declarar `prefix: "/"`.
- Cada proyecto debe tener un `prefix` único.
- Configura `out` únicamente en el `docmd.config.json` raíz, no en las configuraciones de subproyectos.

## Relacionado

::: grids
    ::: grid
        ::: tile "Versionado" url:"./versioning.md" icon:"git-branch" description:"Combina documentación multiversión dentro de cualquier proyecto del espacio de trabajo." /:::
    :::
    ::: grid
        ::: tile "Guía del blog sobre espacios de trabajo e i18n" url:"../blog/multi-repo-workspaces.md" icon:"newspaper" description:"Descubre cómo docs.docmd.io combina espacios de trabajo, versiones y 4 idiomas." /:::
    :::
:::
