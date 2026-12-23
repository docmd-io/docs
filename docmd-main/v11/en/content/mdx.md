---
title: "MDX Components"
description: "Write JSX tags, built-in component mappings, attributes, and sandboxed JavaScript expressions in .md and .mdx files using lite-mdx."
type: reference
---

`@docmd/plugin-mdx` (powered by `lite-mdx`) compiles JSX components and inline expressions at build time into native HTML and `docmd` containers with zero client-side React runtime. Both `.md` and `.mdx` files are supported, and you can mix JSX tags freely alongside `::: container` blocks in the same page.

## Enabling MDX

`@docmd/plugin-mdx` is bundled with `@docmd/core` and runs automatically. To register custom JSX components or shared expression scope, configure `plugins.mdx` in `docmd.config.ts` or `docmd.config.js` (or enable explicitly in `docmd.config.json`):

```json "docmd.config.json"
{
  "plugins": {
    "mdx": {}
  }
}
```

## Built-in component mappings

Ten common documentation components map directly to native `docmd` containers: `Callout`, `Card`, `Cards`, `Grid`, `Badge`, `Tag`, `Steps`, `Step`, `Tabs`, and `Tab`.

### Callouts

```jsx
<Callout type="tip" title="Zero runtime overhead">
  Standard Markdown such as **bold**, `code`, and lists renders normally inside JSX blocks.
</Callout>
```

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | `string` | `"info"` | Visual style: `info`, `tip`, `warning`, or `danger`. |
| `title` | `string` | `undefined` | Heading shown at the top of the callout. |
| `icon` | `string` | `undefined` | Optional Lucide or Iconify icon identifier. |

### Cards and grids

```jsx
<Cards cols={2}>
  <Card title="Quick Start" href="/getting-started/quick-start" icon="rocket">
    Build your first documentation site in under a minute.
  </Card>
  <Card title="CLI Reference" href="/reference/cli-commands" icon="terminal">
    All 14 CLI commands, flags, and diagnostic checks.
  </Card>
</Cards>
```

### Badges and tags

```jsx
<Badge text="v0.11.0" type="info" />
<Tag text="Stable" type="success" />
```

### Tabs and compound notation

Both nested tags (`<Tabs>` + `<Tab>`) and dotted compound notation (`<Tabs.Tab>`) are supported:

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

### Steps

```jsx
<Steps>
  <Step title="Initialise project">
    Run `npx @docmd/core init` in your repository.
  </Step>
  <Step title="Build static site">
    Run `npx @docmd/core build` to generate `./site/`.
  </Step>
</Steps>
```

## JSX attributes and expressions

`lite-mdx` supports string attributes, numeric/boolean braces (`cols={3}`), boolean shorthand (`interactive`), object/array literals (`config={{ theme: "dark" }}`), spread attributes (`{...props}`), and JSX comments (`{/* hidden note */}`).

Interpolate frontmatter, site configuration, or sandboxed expressions inside `{ }`:

```mdx
---
title: "SDK Reference"
version: "0.11.0"
---

Documentation for **{config.title}** (release `{frontmatter.version}`).
Copyright © {new Date().getFullYear()} docmd.io.
```

::: callout info "Sandboxed evaluation and code isolation" icon:shield
Expressions evaluate inside a restricted build-time sandbox with access only to `frontmatter`, `config`, custom `scope`, and safe built-ins. JSX inside fenced code blocks and inline backticks is preserved literally and never executed.
:::

## Custom components and scope

Register custom render functions and shared scope variables in `docmd.config.ts` or `docmd.config.mjs`:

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

Custom components override built-in mappings when given the same name.

## Native containers vs MDX

| Capability | Native containers (`:::`) | MDX components (`<Tag>`) |
| :--- | :--- | :--- |
| Authoring style | Pure Markdown | JSX / React-like |
| Variable interpolation | `{{ variable }}` | `{frontmatter.key}` / `{expr}` |
| Migration ergonomics | Cleanest plain text | Drop-in compatible with Docusaurus / Nextra |
| Client JS runtime | None | None (compiled at build time) |

## Related

::: grids
    ::: grid
        ::: tile "Containers Directory" url:"./containers/index.md" icon:"blocks" description:"Explore native Markdown containers that require no JSX." /:::
    :::
    ::: grid
        ::: tile "lite-mdx Library" url:"/lite-mdx/" icon:"package" description:"Read the standalone lite-mdx parser and compiler documentation." /:::
    :::
:::
