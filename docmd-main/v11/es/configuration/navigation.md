---
title: "Navegación"
description: "Estructura la navegación lateral, organiza categorías y configura iconos para lectores y motores de búsqueda en docmd."
---

`docmd` ofrece control explícito sobre la jerarquía de navegación de tu sitio. Una barra lateral bien estructurada crea una secuencia lógica de lectura y optimiza tanto la experiencia de navegación SPA como la indexación en buscadores.

## El esquema de navegación

El arreglo `navigation` en `docmd.config.json` controla la barra lateral. Cada objeto representa un enlace directo a una página o un grupo de categoría anidado:

```json "docmd.config.json"
{
  "navigation": [
    { "title": "Overview", "path": "/", "icon": "home" },
    { "title": "Quick Start", "path": "/getting-started/quick-start", "icon": "rocket" }
  ]
}
```

## Propiedades admitidas en cada enlace

Cada elemento del arreglo de navegación admite las siguientes propiedades:

| Propiedad | Tipo | Obligatoria | Descripción |
| :--- | :--- | :--- | :--- |
| `title` | `String` | Sí | Etiqueta del menú mostrada en la barra lateral. |
| `path` | `String` | No | Ruta URL de destino. Las rutas locales relativas deben empezar por una barra inicial (`/`). |
| `icon` | `String` | No | Nombre de cualquier [icono Lucide](external:https://lucide.dev/icons) en formato kebab-case (p. ej., `git-branch`). |
| `children` | `Array` | No | Arreglo de elementos de navegación anidados que definen un submenú. |
| `collapsible`| `Boolean`| No | Si es `true`, permite desplegar o plegar grupos de categorías. |
| `external` | `Boolean`| No | Si es `true`, abre el enlace de destino en una nueva pestaña del navegador. |
| `badge` | `String \| Object` | No | Insignia tipo píldora o etiqueta de método HTTP mostrada en el borde derecho (alias: `tag`). |

## Organización de grupos de navegación

Estructura tu barra lateral usando dos patrones principales de agrupación:

### Encabezados de categoría interactivos (página índice + hijos)

Define `path` junto con `children` para una sección de categoría. Al hacer clic en el encabezado se navega a la página índice y se alterna la visibilidad de los elementos hijos:

```json "docmd.config.json"
{
  "title": "Cloud Services",
  "path": "/cloud/overview", 
  "children": [
    { "title": "AWS Setup", "path": "/cloud/aws" },
    { "title": "GCP Setup", "path": "/cloud/gcp" }
  ]
}
```

### Etiquetas de categoría estáticas (solo encabezados de grupo)

Omite la propiedad `path`. El encabezado de categoría actúa como un título no clicable que agrupa enlaces relacionados:

```json "docmd.config.json"
{
  "title": "Formatting & Elements",
  "icon": "layout-grid",
  "children": [
    { "title": "Syntax Guide", "path": "/content/syntax" },
    { "title": "Rich Containers", "path": "/content/containers" }
  ]
}
```

## Migas de pan contextuales

El motor calcula dinámicamente migas de pan contextuales para cada página y las muestra encima del encabezado principal:

- **Trazado automático de ruta**: el motor recorre la ruta activa a través del árbol de navegación para construir los segmentos.
- **Indicador de página activa**: el documento actual se muestra como último elemento sin enlace.
- **Diseño adaptable**: las migas de pan se adaptan dinámicamente a pantallas móviles pequeñas.

Para desactivar las migas de pan globalmente, actualiza `layout.breadcrumbs`:

```json "docmd.config.json"
{
  "layout": {
    "breadcrumbs": false
  }
}
```

## Resolución en cascada de la navegación

`docmd` emplea una resolución en cascada donde gana el archivo más cercano. Esto permite que subcarpetas versionadas o localizadas definan su propia barra lateral sin duplicar la configuración global:

```text
my-project/
├── docmd.config.json         [Nivel 3: Configuración global] - Respaldo por defecto
├── docs-v1.0/ 
│   ├── navigation.json       [Nivel 2: Navegación de versión] - Sobrescribe la global
│   └── zh/
│       └── navigation.json   [Nivel 1: Navegación de idioma] - Máxima prioridad
```

1. **Nivel 1 (específico de idioma)**: `navigation.json` dentro de una carpeta de idioma sobrescribe la navegación para ese idioma y versión.
2. **Nivel 2 (específico de versión)**: `navigation.json` dentro de una carpeta de versión sobrescribe la navegación global para ese lanzamiento.
3. **Nivel 3 (base global)**: el arreglo `navigation` en `docmd.config.json` actúa como respaldo base.

### Protección contra enlaces rotos

Durante la resolución de respaldo de nivel 2 o 3, el motor comprueba si los archivos de destino existen en disco. Las rutas inexistentes se filtran automáticamente de la barra lateral renderizada.

## Integración del sistema de iconos

`docmd` incorpora de forma nativa el catálogo completo de **Lucide**. Pasa cualquier nombre oficial de icono Lucide en formato kebab-case (p. ej., `settings`, `folder-open`, `book-marked`) para mostrarlo.

::: callout tip "Optimiza las etiquetas de la barra lateral para motores de IA" icon:sparkles
Mantén los títulos de la barra lateral claros y concisos. Un árbol de navegación bien estructurado ayuda a los agentes de IA a interpretar la arquitectura de tu documentación a través del archivo compilado `llms.txt`.
:::

## Insignias de navegación y etiquetas de métodos HTTP

Añade `badge` (o `tag`) a cualquier elemento en `navigation.json` para destacar páginas nuevas, funciones beta o métodos HTTP de API en las plantillas Default, Classic y Summer:

```json "navigation.json"
[
  { "title": "Blog", "path": "/blog/", "badge": "New" },
  { "title": "List Users", "path": "/api/users", "badge": "GET" },
  { "title": "Create User", "path": "/api/create", "badge": "POST" },
  { "title": "Delete User", "path": "/api/delete", "badge": "DELETE" },
  { "title": "Custom Color", "path": "/v2", "badge": { "text": "v2", "color": "#e11d48" } }
]
```

- **Estilo automático de métodos HTTP**: `GET` (verde), `POST` (azul), `PUT`/`PATCH` (ámbar), `DELETE` (rojo) y `WS`/`SSE` (morado) se muestran automáticamente como etiquetas monoespaciadas.
- **Colores predefinidos y personalizados**: pasa `{ "text": "Beta", "color": "purple" }` usando `accent`, `green`, `blue`, `amber`, `red`, `purple`, `gray` o cualquier color `#hex`.
