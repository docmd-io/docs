---
title: "Plugin Playground"
description: "Configura el entorno interactivo integrado @docmd/plugin-playground, la seguridad al cargar scripts desde archivo y la carga condicional de recursos."
type: plugin
---

::: tag "Integrado" color:"success" /::: `@docmd/plugin-playground` convierte los contenedores `::: playground` y los bloques de código cercados `playground` / `live` en entornos interactivos de JavaScript, HTML y CSS editables y ejecutables en el navegador. Los recursos del cliente se cargan condicionalmente solo en las páginas que incluyen un bloque playground.

::: callout tip "¿Buscas la sintaxis y demostraciones en vivo?" icon:play
Consulta la página del [Contenedor Playground](../content/containers/playground.md) para ver la sintaxis de redacción, los atributos (`live`, `readonly`, `nocode`, `view`, `src`), los atajos de teclado y ejemplos interactivos.
:::

## Configuración rápida

El plugin viene incluido y activado por defecto. Sobrescribe los valores predeterminados o desactívalo globalmente en `docmd.config.json`:

```json "docmd.config.json"
{
  "plugins": {
    "playground": {
      "enabled": true
    }
  }
}
```

## Carga de scripts en tiempo de compilación y seguridad

Cuando un bloque playground usa `src="./path/to/file.js"`, `@docmd/plugin-playground` resuelve e incrusta el archivo fuente durante la compilación:

- **Confinamiento a la raíz del proyecto**: las rutas se resuelven respecto al archivo Markdown actual (o la raíz del espacio de trabajo) y se verifican para impedir recorridos de directorios fuera de la raíz del proyecto.
- **Manejo seguro de archivos faltantes**: si un archivo referenciado se ha movido o no existe, el playground muestra un aviso en línea sin interrumpir la compilación.
- **Ejecución aislada**: las vistas previas de HTML/CSS se ejecutan dentro de iframes aislados, mientras que los ejecutores de JavaScript capturan la salida de `console.log`, `console.info`, `console.warn` y `console.error` en el panel de consola integrado.

## Integración con el entorno de ejecución del cliente

Dentro de los playgrounds de JavaScript, los fragmentos pueden leer variables de compilación y leer o escribir variables reactivas mediante `window.docmd.var.get()` y `window.docmd.var.set()`.

## Relacionado

::: grids
    ::: grid
        ::: tile "Contenedor Playground" url:"../content/containers/playground.md" icon:"play" description:"Sintaxis completa, demostraciones de JS/HTML en vivo, carga con src y atajos de teclado." /:::
    :::
    ::: grid
        ::: tile "Variables del entorno del cliente" url:"../variables/runtime-personalisation.md" icon:"braces" description:"Usa valores reactivos de docmd.var dentro de playgrounds en vivo." /:::
    :::
:::
