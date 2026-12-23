---
title: "Secciones desplegables"
description: "Incorpora acordeones interactivos para preguntas frecuentes, datos técnicos detallados y contenido opcional en docmd."
---

El contenedor `collapsible` crea un acordeón HTML `<details>` interactivo y desplegable. Es ideal para preguntas frecuentes y opciones de configuración extensas, ya que mantiene los detalles secundarios accesibles sin saturar la vista principal de la documentación.

## Sintaxis del contenedor

```markdown
::: collapsible [open] [title:"Texto del encabezado"] [icon:icon_name] # Apertura del desplegable
Contenido interactivo interno (texto Markdown, bloques de código, listas, avisos)...
::: /collapsible # Etiqueta de cierre explícita
```

## Funciones y atributos compatibles

| Parámetro / Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| **Indicador de expansión** | `open` | Opcional. Muestra el acordeón expandido desde la carga inicial de la página. |
| **Título del resumen** | `"String"` \| `title:"..."` | Texto de encabezado que se muestra en la barra desplegable (primer argumento posicional o `title:"..."`). |
| **Iconografía** | `icon:NAME` | Opcional. Añade un icono de [Lucide](external:https://lucide.dev/icons) antes del texto del resumen. |
| **Alias** | `::: accordion`, `::: details` | Se admiten `::: accordion`, `::: details` y `:::collapsible` sin espacio como alias nativos. |
| **Agrupación** | `::: accordion-group [exclusive]` | Une acordeones apilados en una sola tarjeta con separadores; `exclusive` cierra los elementos hermanos cuando se abre uno. |
| **Etiquetas de cierre** | `::: /collapsible`, `::: /accordion`, `::: /details`, `:::` | Admite etiquetas de cierre explícitas con nombre o cierres genéricos `:::`. |


## Ejemplos de uso

### Estado cerrado por defecto

Una sección desplegable aparece cerrada por defecto, lo que reduce la densidad visual inicial:

```markdown
::: collapsible title:"¿Cómo actualizo @docmd/core?"
Ejecuta `npm update -g @docmd/core` para instalar la última versión estable del motor.
::: /collapsible
```

::: collapsible "¿Cómo actualizo @docmd/core?"
Ejecuta `npm update -g @docmd/core` para instalar la última versión estable del motor.
:::

### Acordeón abierto inicialmente

Usa la palabra clave `open` para las secciones que deben mostrarse expandidas al cargar la página, permitiendo al usuario contraerlas:

```markdown
::: collapsible open title:"Requisitos del entorno"
1. Node.js 20+ (se recomienda LTS)
2. Gestor de paquetes pnpm, npm o yarn
::: /collapsible
```

::: collapsible open "Requisitos del entorno"
1. Node.js 20+ (se recomienda LTS)
2. Gestor de paquetes pnpm, npm o yarn
:::

### Contenido Markdown enriquecido

Los contenedores desplegables aceptan cualquier contenido Markdown, incluidos fragmentos de código y avisos anidados:

````markdown
::: collapsible title:"Ejemplo de respuesta de la API"
```json
{
  "status": "success",
  "data": { "version": "0.11.0" }
}
```
:::
````

::: collapsible "Ejemplo de respuesta de la API"
```json
{
  "status": "success",
  "data": { "version": "0.11.0" }
}
```
:::

### Grupos de acordeones (apilados y modo exclusivo)

Envuelve varios bloques `::: accordion` (o `::: collapsible`) dentro de `::: accordion-group` (alias `::: collapsible-group`) para unirlos en una única tarjeta con separadores limpios. Añade el indicador `exclusive` para que abrir un elemento cierre automáticamente sus hermanos:

```markdown
::: accordion-group exclusive
::: accordion open "¿Cómo funciona el modo exclusivo?"
Abrir otro elemento de este grupo cierra automáticamente este panel.
:::
::: accordion "¿Puedo mezclar ::: accordion y ::: collapsible?"
Sí. Ambos nombres generan exactamente la misma estructura HTML `<details>` accesible.
:::
:::
```

::: accordion-group exclusive
::: accordion open "¿Cómo funciona el modo exclusivo?"
Abrir otro elemento de este grupo cierra automáticamente este panel.
:::
::: accordion "¿Puedo mezclar ::: accordion y ::: collapsible?"
Sí. Ambos nombres generan exactamente la misma estructura HTML `<details>` accesible.
:::
:::

::: callout tip "Búsqueda e indexación para IA" icon:sparkles
El motor de búsqueda en el cliente indexa por completo el contenido dentro de los contenedores desplegables y lo incluye en el flujo de contexto `llms.txt`. Los agentes de IA pueden acceder a los detalles técnicos secundarios mientras la interfaz principal para humanos se mantiene limpia.
:::
