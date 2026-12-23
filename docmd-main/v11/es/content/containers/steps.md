---
title: "Pasos"
description: "Convierte pasos numerados y listas ordenadas en líneas de tiempo visuales y tutoriales claros en docmd."
---

El contenedor `steps` transforma instrucciones secuenciales en líneas de tiempo verticales numeradas con enlaces permanentes al pasar el cursor. Está pensado para tutoriales técnicos y guías paso a paso.

## Sintaxis del contenedor

```markdown
::: steps # Apertura de la línea de tiempo secuencial
::: step [title:"Encabezado del paso"] # Apertura de un paso individual
Contenido del paso 1 (texto Markdown, bloques de código, avisos, imágenes)...
::: /step # Cierre explícito del paso

::: step [title:"Encabezado del paso 2"] # Apertura del segundo paso
Contenido del paso 2...
::: /step
::: /steps # Cierre explícito de la línea de tiempo
```

## Funciones y atributos compatibles

| Parámetro / Elemento | Tipo | Descripción |
| :--- | :--- | :--- |
| **Título del paso** | `"String"` \| `title:"..."` | Texto de encabezado que se muestra en la parte superior de cada nodo (primer argumento posicional o `title:"..."`). |
| **Nodos de línea de tiempo** | Automático | Cada bloque `::: step` incrementa automáticamente el índice del paso (1, 2, 3...). |
| **Subcontenedores** | `::: step` ... `::: /step` | Envoltorios explícitos de cada paso. También se admite la sintaxis clásica de lista ordenada (`1.`, `2.`). |
| **Etiquetas de cierre** | `::: /steps`, `::: /step`, `:::` | Admite etiquetas de cierre explícitas con nombre o cierres genéricos `:::`. |


## Ejemplos de uso

### Secuencia básica de flujo de trabajo

Una secuencia sencilla para tareas de incorporación de desarrolladores usando contenedores explícitos `::: step`:

```markdown
::: steps # Flujo de incorporación
::: step "Inicializar proyecto" # Paso 1
Ejecuta `npx @docmd/core init` para generar la estructura de directorios.
::: /step

::: step "Redactar contenido" # Paso 2
Escribe la documentación usando archivos Markdown estándar.
::: /step

::: step "Compilar y desplegar" # Paso 3
Ejecuta `npx @docmd/core build` para compilar la salida estática de producción.
::: /step
::: /steps
```

::: steps # Flujo de incorporación
::: step "Inicializar proyecto" # Paso 1
Ejecuta `npx @docmd/core init` para generar la estructura de directorios.
::: /step

::: step "Redactar contenido" # Paso 2
Escribe la documentación usando archivos Markdown estándar.
::: /step

::: step "Compilar y desplegar" # Paso 3
Ejecuta `npx @docmd/core build` para compilar la salida estática de producción.
::: /step
::: /steps

### Pasos con contenido enriquecido incrustado

Los pasos admiten bloques de código, avisos y contenedores anidados:

````markdown
::: steps # Guía avanzada de despliegue
::: step "Configurar el entorno"
Define las opciones del proyecto en `docmd.config.json`.

::: callout info title:"Consejo para IDE"
Usa `defineConfig` para activar el autocompletado del IDE en las claves del esquema de configuración.
:::
::: /step

::: step "Generar la compilación de producción"
Ejecuta el comando de compilación para generar un sitio estático optimizado.

```bash
npx @docmd/core build
```
::: /step

::: step "Desplegar en infraestructura"
Publica el directorio compilado `site/` en S3, Cloudflare Pages o Vercel.
::: /step
::: /steps
````

::: steps # Guía avanzada de despliegue
::: step "Configurar el entorno"
Define las opciones del proyecto en `docmd.config.json`.

::: callout info "Consejo para IDE"
Usa `defineConfig` para activar el autocompletado del IDE en las claves del esquema de configuración.
:::
::: /step

::: step "Generar la compilación de producción"
Ejecuta el comando de compilación para generar un sitio estático optimizado.

```bash
npx @docmd/core build
```
::: /step

::: step "Desplegar en infraestructura"
Publica el directorio compilado `site/` en S3, Cloudflare Pages o Vercel.
::: /step
::: /steps

## Sintaxis clásica de lista ordenada

La documentación existente que utiliza listas numeradas `1.` dentro de `::: steps` sigue analizándose sin cambios:

```markdown
::: steps
1.  **Configurar el entorno**
    Define las opciones en `docmd.config.json`.
::: /steps
```
