---
title: "空白（无样式）页面"
description: "通过 layout: blank 渲染无框架的自定义 HTML 与 CSS 页面，支持按需启用核心组件以及 data-i18n 字符串替换。"
type: guide
---

使用 `layout: blank`（别名 `raw`、`none`、`no-style`，或旧版 `noStyle: true`）可以移除所有默认的 `docmd` 页面框架（侧边栏、页头、页脚以及模板 CSS）。`docmd` 仍然会编译 Markdown、运行插件、注入 SEO 元标签，并输出干净的 HTML 文档，让你完全掌控页面标记和样式。

## 基本用法

```markdown
---
title: "Custom Showcase"
layout: blank
---

<main style="max-width: 960px; margin: 4rem auto; font-family: system-ui;">
  <h1>Built with docmd</h1>
  <p>Zero template CSS, full markup control.</p>
</main>
```

## 按需启用核心组件

从空白画布出发，你可以通过 frontmatter 中的 `components:` 按需重新启用核心 `docmd` 组件：

| 组件 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `meta` | `true` | 注入 `<title>`、SEO 元标签以及 OpenGraph / Twitter 卡片。 |
| `favicon` | `true` | 注入站点 favicon 链接。 |
| `css` | `false` | 加载 `docmd-main.css`（使用内置网格或容器样式时需要）。 |
| `theme` | `false` | 注入当前配色变量与浅色/深色外观规则。 |
| `highlight` | `false` | 加载代码块语法高亮样式表。 |
| `menubar` | `false` | 渲染已配置的顶部导航菜单栏。 |
| `sidebar` | `false` | 渲染文档导航侧边栏。 |
| `footer` | `false` | 渲染已配置的站点页脚。 |
| `scripts` | `false` | 加载交互式容器脚本与客户端运行时。 |
| `spa` | `false` | 启用 SPA 导航（需要 `scripts: true`）。 |

```yaml
---
title: "Composable Landing"
layout: blank
components:
  meta: true
  favicon: true
  css: true
  theme: true
  menubar: true
  scripts: true
---
```

## 自定义 HTML 的字符串替换国际化

当在[本地化](../configuration/localisation/index.md)中启用了 `stringMode: true` 时，`docmd` 可以通过 `data-i18n` 属性和 `assets/i18n/<locale>.json` 中的 JSON 词典，翻译 `layout: blank` 页面里的自定义 HTML 内容。

### 配置步骤

1. 在 `assets/i18n/` 下为每种语言创建一个扁平结构的 JSON 词典：

```json "assets/i18n/en.json"
{
  "hero.title": "Markdown to Production Docs",
  "hero.subtitle": "One source, one command.",
  "cta.start": "Get Started"
}
```

2. 为 HTML 元素添加 `data-i18n` 属性：

```html
<h1 data-i18n="hero.title">Markdown to Production Docs</h1>
<p data-i18n="hero.subtitle">One source, one command.</p>
<input data-i18n-placeholder="search.hint" placeholder="Search...">
<p data-i18n-html="hero.note">Static HTML. <br>Fast SPA navigation.</p>
```

- **`data-i18n="key"`**：替换 `textContent`
- **`data-i18n-{attr}="key"`**：翻译指定属性，例如 `placeholder`、`title` 或 `aria-label`
- **`data-i18n-html="key"`**：替换内部 HTML

### 构建时替换与原地切换

- **构建时替换（`i18n.stringMode: true`）**：在编译阶段解析所有 `data-i18n` 属性，生成对搜索引擎友好的静态 `/{locale}/` HTML 文件。
- **原地切换（`i18n.inPlace: true`）**：加载 `docmd-i18n-strings.js`，通过 `window.DOCMD_I18N_STRINGS.switchLocale("de")` 在不跳转 URL 的情况下动态替换文本，并在完成后触发 `docmd:i18n-applied` DOM 事件。

::: callout info "向后兼容" icon:info
现有使用 `noStyle: true` 的页面会自动映射到 `layout: blank`，无需修改即可继续正常运行。
:::

## 相关内容

::: grids
    ::: grid
        ::: tile "本地化配置" url:"../configuration/localisation/index.md" icon:"languages" description:"配置多语言路由、回退策略和字符串替换模式。" /:::
    :::
    ::: grid
        ::: tile "落地页布局" url:"./landing.md" icon:"layout-dashboard" description:"在全宽页面上保留模板的页头与页脚。" /:::
    :::
:::
