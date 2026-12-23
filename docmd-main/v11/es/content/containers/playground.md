---
title: "Entorno interactivo"
description: "Incrusta entornos ejecutables de JavaScript, vistas previas de componentes HTML en vivo, selectores Live/Code y scripts activos del repositorio con el contenedor ::: playground."
---

El contenedor `::: playground` convierte ejemplos de código estático en entornos interactivos e independientes. Los lectores pueden editar código directamente, ejecutarlo con un clic o un atajo de teclado, inspeccionar salidas estructuradas de consola, alternar entre la vista en vivo y el código subyacente y previsualizar componentes HTML/CSS en tiempo real.

::: callout info "Arquitectura sin configuración" icon:zap
El entorno de ejecución de playground está construido con JavaScript y CSS puros, sin frameworks pesados. Las páginas que no utilizan playgrounds cargan cero bytes adicionales.
:::

## Sintaxis del contenedor

````markdown
# Contenedor de bloque estándar
::: playground [title:"Título de la barra"] [icon:icon_name] [live] [view:"code"|"live"] [tab:"preview"|"console"]
// Fragmento de código JavaScript o HTML/CSS
::: /playground # Cierre explícito del contenedor

# Script vinculado con cierre automático
::: playground src="./path/to/script.js" [title:"Título de la barra"] [icon:icon_name] [live] /:::

# Bloque de código abreviado
```js playground [title:"Título de la barra"] [icon:icon_name] [live]
// Fragmento de código JavaScript
```
````

## Funciones y atributos compatibles

| Parámetro / Atributo | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| **Título** | `"String"` \| `title:"..."` | Derivado o `"Playground"` | Etiqueta del encabezado en la barra de herramientas (primer parámetro posicional o `title:"..."`). |
| **Archivo fuente** | `src:PATH` \| `file:PATH` | Ninguno | Ruta relativa a un archivo de script externo para incrustarlo en el editor del playground. |
| **Iconografía** | `icon:NAME` | `"play"` | Opcional. Nombre de icono de [Lucide](external:https://lucide.dev/icons) mostrado junto al título (por ejemplo, `icon:code`, `icon:cpu`, `icon:layout`). |
| **Lenguaje** | `lang:LANG` | Derivado (`"js"`) | Anulación explícita del lenguaje (`js`, `html`, `css`). Se deduce de las extensiones de archivo o de los bloques de código internos. |
| **Ejecución automática** | `live` | `false` | Cuando está presente, ejecuta el código automáticamente al cargar la página. |
| **Vista inicial** | `view:"code"` \| `view:"live"` | `"live"` | Modo de vista inicial activo (`"live"` para salida/vista previa o `"code"` para abrir directamente en el editor). |
| **Subpestaña de salida** | `tab:"preview"` \| `tab:"console"` | `"console"` o `"preview"` | Subpestaña de salida activa que se muestra (`"preview"` o `"console"`). También se admite el indicador `preview`. |
| **Modo sin código** | `nocode` | `false` | Cuando está presente (o `code:false`), oculta el botón "Code" del selector superior y muestra solo la vista previa en vivo. |
| **Solo lectura** | `readonly` | `false` | Bloquea la edición en el editor de código mientras permite ejecutar el código. |
| **Diseño** | `layout:"stacked"` \| `"split"` | `"stacked"` | Define la presentación: vista unificada de un solo panel con selector Play/Code por defecto, o `"split"` en paralelo. |
| **Etiquetas de cierre** | `::: /playground`, `/:::`, `:::` | Cierre estándar | Admite cierre explícito `::: /playground`, cierre automático `/:::` o cierre genérico `:::`. |

::: callout warning "Aviso de seguridad y ejecución de scripts" icon:shield-alert
Todo el código del playground se ejecuta completamente en el cliente dentro de la sesión del navegador del lector. Las vistas previas HTML se ejecutan dentro de un iframe aislado con origen opaco (`null`), impidiendo el acceso al DOM principal o a las cookies. Cuando uses la ejecución automática `live`, asegúrate de que los fragmentos provengan de fuentes de documentación de confianza.
:::

## Ejemplos de uso

### Ejecutor interactivo de JavaScript

Playground de bloque estándar que demuestra `console.log`, `console.info`, `console.warn` y valores de retorno:

````markdown
::: playground title="Demostración de consola y retorno en JavaScript" icon:code live
```js
console.log("Hello from docmd!");
console.info("Status payload:", { status: "active", version: "0.9.9" });
console.warn("Notice: demo warning");
return "Execution completed successfully";
```
::: /playground
````

::: playground title="Demostración de consola y retorno en JavaScript" icon:code
```js
console.log("Hello from docmd!");
console.info("Status payload:", { status: "active", version: "0.9.9" });
console.warn("Notice: demo warning");
return "Execution completed successfully";
```
::: /playground

### Vista previa en vivo de componentes HTML

Cuando el lenguaje del playground es `html` (o `lang:html`), el playground selecciona automáticamente el panel **Preview** y renderiza el HTML/CSS dentro de un marco aislado:

````markdown
::: playground title="Vista previa interactiva de componente" icon:layout live
```html
<div style="padding: 18px; border-radius: 10px; background: #0f172a; color: #38bdf8; font-family: system-ui, sans-serif; border: 1px solid #1e293b;">
  <div style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
    <span style="display:inline-block; width:10px; height:10px; border-radius:50%; background:#10b981;"></span>
    <strong style="color:#f8fafc; font-size:14px;">Vista previa instantánea de componente</strong>
  </div>
  <p style="margin:0 0 12px 0; font-size:13px; color:#94a3b8; line-height:1.5;">
    Alterna entre la vista en vivo <strong>Play</strong> y la vista <strong>Code</strong> usando el selector de la barra.
  </p>
  <button style="padding:6px 14px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-size:12px; font-weight:600; cursor:pointer;" onclick="console.log('Acción disparada desde la vista previa del componente')">
    Ejecutar registro en consola
  </button>
</div>
```
::: /playground
````

::: playground title="Vista previa interactiva de componente" icon:layout live
```html
<div style="padding: 18px; border-radius: 10px; background: #0f172a; color: #38bdf8; font-family: system-ui, sans-serif; border: 1px solid #1e293b;">
  <div style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
    <span style="display:inline-block; width:10px; height:10px; border-radius:50%; background:#10b981;"></span>
    <strong style="color:#f8fafc; font-size:14px;">Vista previa instantánea de componente</strong>
  </div>
  <p style="margin:0 0 12px 0; font-size:13px; color:#94a3b8; line-height:1.5;">
    Alterna entre la vista en vivo <strong>Play</strong> y la vista <strong>Code</strong> usando el selector de la barra.
  </p>
  <button style="padding:6px 14px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-size:12px; font-weight:600; cursor:pointer;" onclick="console.log('Acción disparada desde la vista previa del componente')">
    Ejecutar registro en consola
  </button>
</div>
```
::: /playground

### Variables reactivas e integración con el entorno de ejecución de docmd

Los playgrounds tienen acceso al objeto global de ejecución `window.docmd` y a las variables reactivas:

````markdown
::: playground title="Explorador de variables reactivas" icon:sparkles live
```js
const buildYear = docmd.var.get("docmd.buildYear");
const siteTitle = docmd.var.get("site.title");

console.log("Site Title:", siteTitle);
console.log("Build Year:", buildYear);

// Modifica una variable reactiva en el cliente
docmd.var.set("user.plan", "Enterprise");
console.info("Updated user plan to:", docmd.var.get("user.plan"));
return `Current Year: ${buildYear}`;
```
::: /playground
````

::: playground title="Explorador de variables reactivas" icon:sparkles
```js
const buildYear = docmd.var.get("docmd.buildYear");
const siteTitle = docmd.var.get("site.title");

console.log("Site Title:", siteTitle);
console.log("Build Year:", buildYear);

// Modifica una variable reactiva en el cliente
docmd.var.set("user.plan", "Enterprise");
console.info("Updated user plan to:", docmd.var.get("user.plan"));
return `Current Year: ${buildYear}`;
```
::: /playground

### Vista inicial centrada en el código

Configura el playground para que se abra directamente en el editor de código al cargar la página, manteniendo accesible el selector instantáneo "Play":

````markdown
::: playground view:"code" title="Algoritmo factorial (código primero)" icon:code live
```js
// Calcula el factorial de forma recursiva
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const num = 5;
const result = factorial(num);
console.log(`Factorial of ${num} is:`, result);
return result;
```
::: /playground
````

::: playground view:"code" title="Algoritmo factorial (código primero)" icon:code
```js
// Calcula el factorial de forma recursiva
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const num = 5;
const result = factorial(num);
console.log(`Factorial of ${num} is:`, result);
return result;
```
::: /playground

### Script vinculado activo

Enlaza directamente a un script activo de tu repositorio con el atributo `src`:

````markdown
::: playground src="./snippets/counter.js" title="Script vinculado activo" icon:cpu live /:::
````

::: playground src="./snippets/counter.js" title="Script vinculado activo" icon:cpu /:::

::: callout tip "Sincronización continua de código" icon:refresh-cw
Cuando usas `src="./path/to/file"`, `docmd` resuelve el archivo en tiempo de compilación respecto a tu página de documentación o a la raíz del proyecto. Al actualizar tu código base, los ejemplos de documentación se actualizan automáticamente en la siguiente compilación sin ediciones manuales. Si falta un archivo fuente o cambia de ubicación, `docmd` muestra un banner de advertencia claro sin interrumpir la compilación.
:::

### Bloque de código abreviado

Para fragmentos rápidos sin anidar contenedores de bloque, añade `playground` directamente a cualquier bloque de código Markdown estándar:

````markdown
```js playground title="Ejecutor rápido de Fibonacci" icon:zap
function fib(n) {
  return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

console.log("Fib(10) =", fib(10));
return fib(10);
```
````

```js playground title="Ejecutor rápido de Fibonacci" icon:zap
function fib(n) {
  return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

console.log("Fib(10) =", fib(10));
return fib(10);
```

## Atajos de teclado

El editor de playground incluye atajos de teclado estándar de IDE para iterar con rapidez:

| Atajo | Descripción |
| :--- | :--- |
| <kbd class="docmd-kbd">Cmd</kbd> + <kbd class="docmd-kbd">Enter</kbd> / <kbd class="docmd-kbd">Ctrl</kbd> + <kbd class="docmd-kbd">Enter</kbd> | Ejecuta el bloque de código activo. |
| <kbd class="docmd-kbd">Tab</kbd> | Inserta una sangría de 2 espacios en lugar de cambiar el foco del navegador. |
| <kbd class="docmd-kbd">Shift</kbd> + <kbd class="docmd-kbd">Tab</kbd> | Reduce la sangría de la línea actual o de la selección. |

## Documentación relacionada

Para conocer los detalles técnicos avanzados sobre los hooks de análisis del AST, la resolución de scripts en tiempo de compilación, el manejo seguro de errores y las opciones globales de configuración, consulta la **[Arquitectura y referencia técnica del complemento Playground](../../plugins/playground.md)**.
