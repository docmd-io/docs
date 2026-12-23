---
title: "Componentes MDX"
description: "Escribe etiquetas JSX, componentes integrados, atributos y expresiones JavaScript aisladas en archivos .md y .mdx mediante lite-mdx."
type: reference
---

`@docmd/plugin-mdx` (impulsado por `lite-mdx`) compila componentes JSX y expresiones en línea en tiempo de compilación a HTML nativo y contenedores de `docmd` sin ningún entorno de ejecución React en el cliente. Admite tanto archivos `.md` como `.mdx`, y puedes mezclar etiquetas JSX libremente junto con bloques `::: container` en la misma página.

## Activación de MDX

`@docmd/plugin-mdx` viene incluido con `@docmd/core` y se ejecuta automáticamente. Para registrar componentes JSX personalizados o un ámbito compartido de expresiones, configura `plugins.mdx` en `docmd.config.ts` o `docmd.config.js` (o actívalo explícitamente en `docmd.config.json`):

```json "docmd.config.json"
{
  "plugins": {
    "mdx": {}
  }
}
```

## Asignaciones de componentes integrados

Diez componentes habituales de documentación se asignan directamente a contenedores nativos de `docmd`: `Callout`, `Card`, `Cards`, `Grid`, `Badge`, `Tag`, `Steps`, `Step`, `Tabs` y `Tab`.

### Avisos

```jsx
<Callout type="tip" title="Sin sobrecarga en tiempo de ejecución">
  El Markdown estándar como **negrita**, `código` y listas se renderiza con normalidad dentro de bloques JSX.
</Callout>
```

| Prop | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `type` | `string` | `"info"` | Estilo visual: `info`, `tip`, `warning` o `danger`. |
| `title` | `string` | `undefined` | Encabezado mostrado en la parte superior del aviso. |
| `icon` | `string` | `undefined` | Identificador opcional de icono de Lucide o Iconify. |

### Tarjetas y cuadrículas

```jsx
<Cards cols={2}>
  <Card title="Inicio rápido" href="/getting-started/quick-start" icon="rocket">
    Crea tu primer sitio de documentación en menos de un minuto.
  </Card>
  <Card title="Referencia CLI" href="/reference/cli-commands" icon="terminal">
    Los 14 comandos CLI, opciones y comprobaciones de diagnóstico.
  </Card>
</Cards>
```

### Insignias y etiquetas

```jsx
<Badge text="v0.11.0" type="info" />
<Tag text="Estable" type="success" />
```

### Pestañas y notación compuesta

Se admiten tanto etiquetas anidadas (`<Tabs>` + `<Tab>`) como notación compuesta con punto (`<Tabs.Tab>`):

```jsx
<Tabs>
  <Tabs.Tab label="pnpm">
    ```bash
    pnpm add -D @docmd/core
    ```
  </Tabs.Tab>
  <Tabs.Tab label="npm">
    ```bash
    npm install -D @docmd/core
    ```
  </Tabs.Tab>
</Tabs>
```

### Pasos

```jsx
<Steps>
  <Step title="Inicializar proyecto">
    Ejecuta `npx @docmd/core init` en tu repositorio.
  </Step>
  <Step title="Compilar sitio estático">
    Ejecuta `npx @docmd/core build` para generar `./site/`.
  </Step>
</Steps>
```

## Atributos y expresiones JSX

`lite-mdx` admite atributos de cadena, llaves numéricas o booleanas (`cols={3}`), forma abreviada booleana (`interactive`), literales de objeto o arreglo (`config={{ theme: "dark" }}`), atributos propagados (`{...props}`) y comentarios JSX (`{/* nota oculta */}`).

Interpola frontmatter, configuración del sitio o expresiones aisladas dentro de `{ }`:

```mdx
---
title: "Referencia del SDK"
version: "0.11.0"
---

Documentación de **{config.title}** (versión `{frontmatter.version}`).
Copyright © {new Date().getFullYear()} docmd.io.
```

::: callout info "Evaluación aislada y aislamiento de código" icon:shield
Las expresiones se evalúan dentro de un entorno aislado en tiempo de compilación con acceso únicamente a `frontmatter`, `config`, el `scope` personalizado y utilidades integradas seguras. El JSX dentro de bloques de código y comillas invertidas en línea se conserva literalmente y nunca se ejecuta.
:::

## Componentes personalizados y ámbito

Registra funciones de renderizado personalizadas y variables compartidas en `docmd.config.ts` o `docmd.config.mjs`:

```js "docmd.config.mjs"
export default {
  plugins: {
    mdx: {
      components: {
        Highlight: (props, children) =>
          `<div class="highlight" data-tone="${props.tone || 'info'}">${children || ''}</div>`
      },
      scope: {
        productName: 'docmd'
      }
    }
  }
};
```

Los componentes personalizados anulan los integrados cuando tienen el mismo nombre.

## Contenedores nativos frente a MDX

| Capacidad | Contenedores nativos (`:::`) | Componentes MDX (`<Tag>`) |
| :--- | :--- | :--- |
| Estilo de escritura | Markdown puro | JSX / estilo React |
| Interpolación de variables | `{{ variable }}` | `{frontmatter.key}` / `{expr}` |
| Facilidad de migración | Texto plano más limpio | Compatible directamente con Docusaurus / Nextra |
| Entorno JS en cliente | Ninguno | Ninguno (compilado en tiempo de compilación) |

## Relacionado

::: grids
    ::: grid
        ::: tile "Directorio de contenedores" url:"./containers/index.md" icon:"blocks" description:"Explora contenedores Markdown nativos que no requieren JSX." /:::
    :::
    ::: grid
        ::: tile "Biblioteca lite-mdx" url:"/lite-mdx/" icon:"package" description:"Lee la documentación independiente del analizador y compilador lite-mdx." /:::
    :::
:::
