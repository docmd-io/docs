---
title: "MDX 组件"
description: "借助 lite-mdx，在 .md 和 .mdx 文件中使用 JSX 标签、内置组件映射、属性以及沙箱化的 JavaScript 表达式。"
type: reference
---

`@docmd/plugin-mdx`（由 `lite-mdx` 驱动）会在构建时将 JSX 组件和行内表达式直接编译为原生 HTML 与 `docmd` 容器，无需任何客户端 React 运行时。它同时支持 `.md` 和 `.mdx` 文件，你可以在同一个页面中自由混用 JSX 标签与 `::: container` 容器块。

## 启用 MDX

`@docmd/plugin-mdx` 已内置在 `@docmd/core` 中并会自动运行。如需注册自定义 JSX 组件或共享表达式作用域，请在 `docmd.config.ts` 或 `docmd.config.js` 中配置 `plugins.mdx`（或在 `docmd.config.json` 中显式启用）：

```json "docmd.config.json"
{
  "plugins": {
    "mdx": {}
  }
}
```

## 内置组件映射

十个常用的文档组件可直接映射到原生的 `docmd` 容器：`Callout`、`Card`、`Cards`、`Grid`、`Badge`、`Tag`、`Steps`、`Step`、`Tabs` 和 `Tab`。

### 提示框（Callouts）

```jsx
<Callout type="tip" title="零运行时开销">
  在 JSX 块内部，**粗体**、`代码`、列表等标准 Markdown 语法均可正常渲染。
</Callout>
```

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `type` | `string` | `"info"` | 视觉样式：`info`、`tip`、`warning` 或 `danger`。 |
| `title` | `string` | `undefined` | 显示在提示框顶部的标题。 |
| `icon` | `string` | `undefined` | 可选的 Lucide 或 Iconify 图标标识符。 |

### 卡片与网格（Cards & Grids）

```jsx
<Cards cols={2}>
  <Card title="快速开始" href="/getting-started/quick-start" icon="rocket">
    不到一分钟即可构建你的第一个文档站点。
  </Card>
  <Card title="CLI 命令参考" href="/reference/cli-commands" icon="terminal">
    查看全部 14 个 CLI 命令、标志与诊断检查项。
  </Card>
</Cards>
```

### 徽章与标签（Badges & Tags）

```jsx
<Badge text="v0.11.0" type="info" />
<Tag text="稳定版" type="success" />
```

### 标签页与复合写法（Tabs）

同时支持嵌套标签（`<Tabs>` + `<Tab>`）以及点号复合写法（`<Tabs.Tab>`）：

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

### 步骤条（Steps）

```jsx
<Steps>
  <Step title="初始化项目">
    在代码仓库中运行 `npx @docmd/core init`。
  </Step>
  <Step title="构建静态站点">
    运行 `npx @docmd/core build` 生成 `./site/`。
  </Step>
</Steps>
```

## JSX 属性与表达式

`lite-mdx` 支持字符串属性、数字/布尔花括号表达式（`cols={3}`）、布尔简写（`interactive`）、对象/数组字面量（`config={{ theme: "dark" }}`）、展开属性（`{...props}`）以及 JSX 注释（`{/* 隐藏备注 */}`）。

可以在 `{ }` 内插值引用 Frontmatter、站点配置或沙箱表达式：

```mdx
---
title: "SDK 参考"
version: "0.11.0"
---

**{config.title}** 的官方文档（版本 `{frontmatter.version}`）。
Copyright © {new Date().getFullYear()} docmd.io.
```

::: callout info "沙箱求值与代码隔离" icon:shield
表达式在受限的构建期沙箱中求值，仅允许访问 `frontmatter`、`config`、自定义 `scope` 以及安全的内置对象。围栏代码块和行内反引号中的 JSX 会按原样保留，绝不会被执行。
:::

## 自定义组件与作用域

在 `docmd.config.ts` 或 `docmd.config.mjs` 中注册自定义渲染函数与共享作用域变量：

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

当自定义组件与内置映射同名时，自定义组件会覆盖内置映射。

## 原生容器与 MDX 对比

| 能力 | 原生容器（`:::`） | MDX 组件（`<Tag>`） |
| :--- | :--- | :--- |
| 编写风格 | 纯 Markdown | 类 JSX / React 语法 |
| 变量插值 | `{{ variable }}` | `{frontmatter.key}` / `{expr}` |
| 迁移体验 | 最简洁的纯文本格式 | 直接兼容 Docusaurus / Nextra |
| 客户端 JS 运行时 | 无 | 无（构建期编译完成） |

## 相关文档

::: grids
    ::: grid
        ::: tile "容器组件目录" url:"./containers/index.md" icon:"blocks" description:"探索无需编写 JSX 的原生 Markdown 容器。" /:::
    :::
    ::: grid
        ::: tile "lite-mdx 工具库" url:"/lite-mdx/" icon:"package" description:"阅读独立的 lite-mdx 解析器与编译器文档。" /:::
    :::
:::
