---
title: "模板系统"
description: "了解 docmd 模板的工作原理、解析优先级、布局插槽以及官方模板文档入口。"
---

在 `docmd` 中，**模板（Templates）**以独立包的形式负责整体 HTML 布局架构（页头、侧边栏、目录、页脚、导航与各类插槽）。每个模板都会通过其插件描述符声明专属配色方案、字体预设和 CSS 变量。

![模板架构分层示意图](/assets/images/docs/templates-showcase.webp){.size-large .align-centre}

## 官方模板

每个官方模板在项目切换器的 **Templates** 分组中都拥有独立的专属文档站点：

::: grids
    ::: grid
        ::: card title:"Default 模板" icon:sparkles
        内置于 `@docmd/ui`。现代无边框布局，配备精选配色方案与字体预设，无需安装额外包。

        ::: button "打开 Default 文档" /templates/default/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Classic 模板" icon:layout-template
        独立包 `@docmd/template-classic`。完整保留 0.11.0 之前的经典侧边栏布局，附带 Sky、Ruby 与 Retro 配色。

        ::: button "打开 Classic 文档" /templates/classic/ /:::
        ::: /card
    ::: /grid
    ::: grid
        ::: card title:"Summer 模板" icon:sun
        独立包 `@docmd/template-summer`。明亮的顶栏布局与居中搜索体验，内置四套温暖氛围配色（`default`、`terracotta`、`lagoon`、`marigold`）。

        ::: button "打开 Summer 文档" /templates/summer/ /:::
        ::: /card
    ::: /grid
::: /grids

## 选择模板

在 `docmd.config.json` 中设置顶层 `template` 键即可切换模板。`default` 模板开箱即用；外部官方模板可通过 `docmd add` 安装：

```bash
npx @docmd/core add template-classic
# 或
npx @docmd/core add template-summer
```

```json "docmd.config.json"
{
  "template": "default",
  "theme": {
    "appearance": "system",
    "palette": "default",
    "font": "default"
  }
}
```

### 页面级与分区级覆盖

你可以通过配置中的 `templates` 按 URL Glob 为特定分区覆盖模板，也可以在单页 frontmatter 中单独指定：

```markdown
---
title: "Release History"
template: "classic"
---
```

## 解析优先级链

| 优先级 | 来源 | 示例 |
| :--- | :--- | :--- |
| **1** | `frontmatter.template` | `template: "summer"` |
| **2** | `config.templates[glob]` | `"blog/*": "template-blog"` |
| **3** | `config.template` | `"template": "classic"` |
| **4** | `config.theme.template` *（旧版兼容别名）* | `"theme": { "template": "summer" }` |
| **5** | 内置回退 | `@docmd/ui` 内置的 Default 模板 |

## 支持的布局插槽

自定义模板可以覆盖以下 12 个 UI 布局插槽中的任意部分，其余部分自动继承自 `@docmd/ui`：

| 插槽名 | 默认局部模板路径 | 用途 |
| :--- | :--- | :--- |
| `layout` | `templates/layout.ejs` | 主 HTML 文档外壳 |
| `404` | `templates/404.ejs` | 404 未找到错误页面 |
| `toc` | `templates/toc.ejs` | 右侧页面目录栏 |
| `navigation` | `templates/navigation.ejs` | 主侧边栏导航树 |
| `footer` | `templates/partials/footer.ejs` | 站点页脚组件 |
| `menubar` | `templates/partials/menubar.ejs` | 顶部导航菜单栏 |
| `options-menu` | `templates/partials/options-menu.ejs` | 搜索、主题与操作菜单 |
| `project-switcher` | `templates/partials/project-switcher.ejs` | 分组式多项目工作区切换器 |
| `version-dropdown` | `templates/partials/version-dropdown.ejs` | 版本切换下拉菜单 |
| `language-switcher` | `templates/partials/language-switcher.ejs` | 多语言切换器 |
| `banner` | `templates/partials/banner.ejs` | 公告横幅 |
| `cookie-consent` | `templates/partials/cookie-consent.ejs` | Cookie 同意提示条 |

::: callout info "空白页面隔离" icon:info
设置了 `layout: blank`（或旧版 `noStyle: true`）的页面会完全绕过当前激活的模板，改用极简的 `no-style.ejs` 外壳渲染。
:::

## 样式层叠顺序

1. **模板 CSS**：`docmd-main.css`（默认）或当前激活的模板样式表（`classic.css`、`summer.css`）。
2. **配色与字体 CSS**：由 `PluginDescriptor.paletteCss` 声明的单个轻量样式表，仅在启用非默认配色或字体时自动加载。
3. **自定义 CSS 与 JS**：`theme.customCss` 与 `customJs` 始终最后加载。

## 相关资源

- [模板 SDK](../api/templates.md)：编写并发布带有自定义配色方案的独立模板包。
- [自定义 CSS 与 JS](custom-css-js.md)：在任意模板之上叠加自定义样式或脚本。
- [浅色与深色模式](light-dark-mode.md)：配置 `theme.appearance`。
