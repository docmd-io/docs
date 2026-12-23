---
title: "Plugin OpenAPI"
description: "Documentación de referencia de API estática renderizada directamente desde especificaciones OpenAPI 3.x en tiempo de compilación."
---

El plugin `@docmd/plugin-openapi` convierte archivos de especificación OpenAPI 3.x (JSON o YAML) en páginas de referencia de API estructuradas y buscables. Siguiendo la filosofía de ejecución sin JS de `docmd`, cada endpoint, tabla de parámetros y modelo de esquema se compila en HTML estático durante el proceso de compilación.

![Ilustración de compilación estática de OpenAPI](/assets/images/blog/openapi-generation.webp){.size-large .align-centre}

## Opciones de configuración

Configura los parámetros globales de renderizado de OpenAPI en `docmd.config.json`:

| Opción | Tipo | Valor por defecto | Descripción técnica |
| :--- | :--- | :--- | :--- |
| `info` | `boolean` | `true` | Muestra el título, la versión y la descripción de la API desde el bloque `info` de la especificación. |
| `download` | `boolean` | `false` | Añade un enlace de descarga directa para el archivo de especificación JSON/YAML sin procesar. |
| `summaryOnly` | `boolean` | `false` | Renderiza resúmenes de alto nivel de método y ruta sin esquemas completos de parámetros. |
| `console` | `boolean` | `true` | Renderiza las pestañas fijas de fragmentos de código en varios lenguajes (`cURL`, `JavaScript`, `Python`, `Go`) y el panel interactivo de consola API **Live / Mock** junto a cada endpoint (también se acepta `tryIt` como alias). |
| `allowRawHtml` | `boolean` | `false` | Permite HTML sin escapar dentro de las cadenas de descripción de la especificación. |

### Ejemplo de configuración global

```json "docmd.config.json"
{
  "plugins": {
    "openapi": {
      "info": true,
      "download": true,
      "summaryOnly": false
    }
  }
}
```

## Uso y sintaxis

Incrusta una especificación completa o filtra a un único endpoint utilizando el contenedor `::: openapi` o un bloque de código cercado `openapi`:

### Sintaxis de contenedor (especificación completa o endpoint individual)

```markdown
<!-- Renderiza la especificación OpenAPI completa -->
::: openapi ./assets/openapi.yaml /:::

<!-- Renderiza un endpoint específico en su propia página -->
::: openapi ./assets/openapi.yaml POST /v1/users/{id} /:::
```

### Sintaxis de bloque de código cercado

````markdown
```openapi
assets/openapi.json
```
````

## Modo de referencia de API y consola interactiva

Cualquier página que contenga un bloque OpenAPI entra automáticamente en **Modo de referencia de API** (o puedes activarlo manualmente en páginas personalizadas con `layout: reference` en el frontmatter). El modo de referencia oculta el carril derecho del TOC y amplía el lienzo a una vista dividida en 2 columnas en las plantillas Default, Classic y Summer:

- **Columna izquierda**: insignia de método, ruta de endpoint copiable, tablas de parámetros, esquemas de cuerpo de petición y modelos de respuesta desplegables.
- **Columna derecha fija**:
  - **Ejemplos de código sincronizados**: fragmentos generados automáticamente para `cURL`, `JavaScript`, `Python` y `Go` sincronizados entre endpoints mediante `localStorage`.
  - **Consola interactiva de API**: alterna entre el modo **Mock** (que sintetiza respuestas JSON realistas directamente desde `examples` y `schema` de tu OpenAPI para que los sitios estáticos funcionen sin conexión y sin problemas de CORS) y el modo **Live** (`fetch()` real desde el navegador con URL de servidor editable, token Bearer, parámetros de ruta/consulta/cabecera, cuerpo JSON, insignia de estado HTTP y latencia medida).

::: callout tip "Carga condicional de recursos sin peso innecesario" icon:zap
Las hojas de estilo de OpenAPI y el script de la consola interactiva solo se inyectan en las páginas que realmente renderizan un bloque OpenAPI. Las páginas que no son de API no cargan CSS ni JavaScript adicional.
:::

### Salida renderizada en vivo

A continuación se muestra un renderizado interactivo en vivo de `assets/docmd-api.json`:

```openapi
assets/docmd-api.json
```

### Contenido generado de la especificación

El plugin analiza y renderiza:

* **Insignias de método HTTP**: insignias codificadas por color (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
* **Rutas de endpoints**: cadenas de ruta parametrizadas.
* **Tablas de parámetros**: nombre, ubicación (`path`, `query`, `header`, `cookie`), tipo de dato, indicador de obligatoriedad y descripciones.
* **Modelos de petición y respuesta**: tablas estructuradas de esquemas con tipos de campo, formatos, restricciones y valores predeterminados.
* **Ejemplos y cargas útiles**: ejemplos de cuerpo de petición y respuesta en múltiples formatos (`application/json`, `application/xml`, etc.).
* **Desplazamiento contenido de esquemas**: los modelos profundamente anidados se desplazan limpiamente dentro de su contenedor `.oa-table-wrap` sin provocar desbordamientos horizontales en la ventana gráfica.
* **Avisos de obsolescencia**: advertencias en línea para los endpoints marcados con `deprecated: true`.

::: callout tip "Ejecución en tiempo de compilación sin JS" icon:zap
Todas las especificaciones OpenAPI se procesan en HTML estático durante la compilación. No se cargan bibliotecas pesadas de JavaScript en el cliente durante la ejecución, lo que mantiene tiempos de carga mínimos y garantiza una indexación de búsqueda completa.
:::

## Compatibilidad técnica

| Característica de la especificación | Nivel de compatibilidad |
| :--- | :--- |
| OpenAPI 3.x (JSON) | Soporte nativo |
| OpenAPI 3.x (YAML) | Compatible (dependencia `js-yaml`) |
| Swagger 2.0 | Legado (convertir a OpenAPI 3.x antes de compilar) |
| Ejemplos de petición y respuesta | Soporte completo (ejemplos simples y mapas múltiples) |
| Esquemas `$ref` internos | Resolución completa |
| `oneOf` / `anyOf` polimórficos | Renderizados como tipos unión |
| Operaciones obsoletas | Compatibles en línea |
