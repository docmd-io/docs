---
title: "Variables y entorno de ejecución"
description: "Interpola variables de compilación del sitio, configuración, Git y entorno junto con personalización reactiva del usuario en el cliente dentro de archivos Markdown de docmd."
---

Inserta valores dinámicos en Markdown, bloques de código, banners y pies de página usando expresiones `{{ variable }}` en `docmd`. Las variables de compilación resuelven metadatos del sitio, claves de configuración, commits de Git y variables de entorno autorizadas al compilar, mientras que las variables `{{ user.* }}` se hidratan dinámicamente en el navegador sin volver a compilar.

![Ilustración de interpolación de variables y entorno de ejecución](/assets/images/docs/variables-runtime.webp){.size-large .align-centre}

En lugar de escribir de forma fija nombres de empresa, URLs de API, años de publicación o versiones en decenas de archivos Markdown, puedes referenciar variables dinámicas mediante expresiones de plantilla limpias.

```markdown
Te damos la bienvenida a la documentación de **\{{ site.title }}** v\{{ docmd.version }}.
Copyright actual: © \{{ docmd.buildYear }}.
```

::: callout info "Variables evaluadas en vivo en esta compilación" icon:sparkles
El compilador de `docmd` ha resuelto en vivo los siguientes valores durante esta compilación de la documentación:
- **Título del sitio:** {{ site.title }}
- **Versión del compilador:** v{{ docmd.version }}
- **Año de compilación:** © {{ docmd.buildYear }}
- **Rama Git actual:** {{ docmd.gitBranch || "main" }}
- **Commit Git actual:** {{ docmd.gitCommit || "HEAD" }}
- **Slug de la página actual:** `{{ page.slug }}`
:::

## Sintaxis de plantilla

El motor de variables utiliza sintaxis de llaves dobles:

```markdown
\{{ variableName }}
```

### Valores de respaldo predeterminados

Si una variable puede no estar definida siempre (como en vistas previas locales o configuraciones opcionales), indica un valor de respaldo con el operador `||`:

```markdown
Conéctate a nuestro servidor en `\{{ server.endpoint || "https://api.example.com" }}`.
Hola de nuevo, \{{ user.name || 'Invitado' }}.
Compilado para la versión \{{ targetVersion || 2.0 }}.
```

El valor de respaldo puede ser:
* Cadena entre comillas simples: `'example'`
* Cadena entre comillas dobles: `"example"`
* Número: `42` o `2.0`
* Identificador: `default`

### Tolerancia a espacios en blanco

Las expresiones admiten espacios alrededor de los nombres de variables y los operadores de respaldo:

```markdown
\{{   myVar   }}
\{{ env.PORT || "8080" }}
```

## Correspondencia entre sintaxis Markdown y API JavaScript

Cada variable disponible en tus plantillas Markdown se corresponde directamente con el SDK de JavaScript en el cliente (`window.docmd.var.get()`):

| Tipo de variable | Plantilla Markdown | API JavaScript del cliente | Regla de espacio de nombres |
| :--- | :--- | :--- | :--- |
| **Variable de usuario / proyecto** | `\{{ apiEndpoint }}` | `window.docmd.var.get("apiEndpoint")` | Definida en `docmd.config.json` o en el frontmatter. Sin prefijo `docmd.`. |
| **Variable de usuario anidada** | `\{{ cloud.apiEndpoint }}` | `window.docmd.var.get("cloud.apiEndpoint")` | Objeto JSON anidado en configuración. Se recorre con notación de puntos. |
| **Versión del compilador** | `\{{ docmd.version }}` | `window.docmd.var.get("docmd.version")` | Espacio de nombres reservado `docmd.` para metadatos del compilador. |
| **Año de compilación** | `\{{ docmd.buildYear }}` | `window.docmd.var.get("docmd.buildYear")` | Espacio de nombres reservado `docmd.`. |
| **Metadatos de Git** | `\{{ docmd.gitCommit }}` | `window.docmd.var.get("docmd.gitCommit")` | Espacio de nombres reservado `docmd.` o `git.`. |
| **Metadatos del sitio** | `\{{ site.title }}` | `window.docmd.var.get("site.title")` | Espacio de nombres reservado `site.` procedente de la configuración del proyecto. |
| **Sesión dinámica de usuario** | `\{{ user.apiKey }}` | `window.docmd.var.get("user.apiKey")` | Con prefijo `user.` o declarada bajo `dynamic`. Reactiva en el DOM. |

::: callout info "Estándar de espacios de nombres: ¿por qué no `{{ docmd.apiEndpoint }}`?" icon:shield-alert
* El espacio de nombres `docmd.` (`docmd.version`, `docmd.buildYear`, `docmd.gitCommit`, etc.) está **estrictamente reservado a los metadatos internos del compilador de `docmd`**.
* Las variables definidas por el usuario (en `docmd.config.json` o en el frontmatter de una página) **nunca** deben llevar el prefijo `docmd.`. Si defines `"apiEndpoint": "https://api.example.com"`, escribe `{{ apiEndpoint }}` en Markdown y recupérala con `window.docmd.var.get("apiEndpoint")` en JavaScript.
:::

## Ciclo de vida de las variables: compilación frente a ejecución

`docmd` separa claramente el ciclo de vida de las variables en dos fases diferenciadas:

::: mermaid title:"Flujo de resolución de variables" icon:workflow align:center zoom:true
graph TD
    subgraph Source["1. Entradas y definiciones"]
        B1["docmd.config.json<br/>bloque <code>variables</code>"]
        B2["Git y entorno<br/><code>env.*</code>, <code>DOCMD_VAR_*</code>, raíz Git"]
        B3["Metadatos integrados<br/><code>version</code>, <code>buildYear</code>, <code>page.slug</code>"]
    end

    subgraph Compiler["2. Resolución estática al compilar"]
        Source --> VReg["VariableRegistry (@docmd/parser)"]
        VReg --> Interp["Interpolador de Markdown y configuración"]
        Interp --> HTML["HTML estático (cero sobrecarga JS)"]
        Interp --> Markers["Marcadores dinámicos &lt;span data-docmd-var&gt;"]
    end

    subgraph Runtime["3. Entorno reactivo del cliente"]
        Markers --> DRuntime["docmd-runtime.js (window.docmd)"]
        DRuntime --> DOM["Rehidratación en vivo y fragmentos de código"]
        DRuntime --> Events["postMessage entre frames y eventos"]
    end
::: /mermaid

::: grids
    ::: grid
        ::: card "Variables estáticas al compilar" icon:cpu
        Las variables estáticas se compilan directamente en HTML durante `docmd build`. No requieren ejecución de JavaScript en el cliente, no realizan peticiones de red y producen cero desplazamientos de diseño (CLS).
        :::
    :::
    ::: grid
        ::: card "Variables reactivas en el cliente" icon:sparkles
        Las variables dinámicas de sesión (como claves de API y nombres de usuario) se hidratan en vivo mediante `docmd-runtime.js`. Al actualizarse desde JavaScript o mediante entrada del usuario, todas las referencias coincidentes en la página reaccionan al instante.
        :::
    :::
::: /grids

### Variables estáticas de compilación

Las variables resueltas durante `docmd build` se incrustan directamente en el HTML estático. No añaden sobrecarga de JavaScript en el cliente ni provocan saltos de diseño.

### Variables dinámicas reactivas

Las variables marcadas como dinámicas o que contienen atributos de sesión de usuario (como `user.name` o `user.apiKey`) se envuelven en marcadores DOM discretos:

```html
<span data-docmd-var="user.name" class="docmd-var">Guest</span>
```

En tiempo de ejecución, `docmd-runtime.js` rellena y sincroniza automáticamente estos valores en toda la página, en los fragmentos de código y durante las transiciones de navegación SPA sin recargar.

## Arquitectura: separación entre motor e interfaz

Para garantizar la máxima velocidad y estabilidad, `docmd` mantiene una frontera estricta entre la presentación de la interfaz y el entorno dinámico sin cabeza:

* **`docmd-runtime.js`**: motor dinámico sin interfaz cargado en todas las plantillas (`default`, `summer`, etc.). Gestiona registros de variables, suscripciones, almacenamiento en el cliente y eventos entre ventanas. Nunca interfiere con animaciones ni estilos del DOM.
* **`docmd-main.js`**: script de presentación de la interfaz encargado del cambio de tema, menús móviles, navegación SPA e interacciones del DOM. En cada transición SPA dispara `window.docmd.sync()` para asegurar que las variables dinámicas sigan hidratadas.

::: callout tip "Compatibilidad universal" icon:check-circle
Como `docmd-runtime.js` se incluye en todas las plantillas, cualquier tema personalizado o plugin de diseño de terceros hereda automáticamente el soporte de variables y la personalización dinámica sin pasos adicionales.
:::

## Siguientes pasos

Explora la guía completa en todos los temas de variables:

::: grids
    ::: grid
        ::: card "Variables integradas" icon:terminal
        Variables de sistema integradas para años de compilación, fechas, versiones y metadatos de Git.
        [Leer guía](./built-in-variables.md)
        :::
    :::
    ::: grid
        ::: card "Variables de configuración y personalizadas" icon:settings
        Declaración de variables en `docmd.config.json` y uso en pies de página, banners y documentos.
        [Leer guía](./config-variables.md)
        :::
    :::
::: /grids

::: grids
    ::: grid
        ::: card "Variables de entorno" icon:server
        Variables de entorno de CI/CD y promoción sin prefijo con `DOCMD_VAR_*`.
        [Leer guía](./environment-variables.md)
        :::
    :::
    ::: grid
        ::: card "Entorno del cliente y personalización" icon:sparkles
        SDK del cliente (`window.docmd`), sesiones reactivas y bloques de código interactivos.
        [Leer guía](./runtime-personalisation.md)
        :::
    :::
::: /grids
