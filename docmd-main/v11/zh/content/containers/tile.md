---
title: "预览磁贴"
description: "在 docmd 中构建带图标、封面图、徽章和等高网格布局的富媒体链接预览卡片。"
---

`tile` 容器（别名 `preview-tile`）可创建整卡可点击的导航预览卡片，支持搭配 Lucide 图标徽章或 16:9 封面横幅、可选的状态徽章、Markdown 描述文本以及底部对齐的行动号召栏。单独使用时磁贴会自动占满整行宽度，放入 `::: grids` 内则会自动拉伸为等高对齐。

## 容器语法

### 图标磁贴

```markdown
::: tile "快速开始" url:"/getting-started/quick-start" icon:"rocket" badge:"指南" cta:"阅读指南"
不到 30 秒即可安装 docmd 并编译你的第一个文档站点。
:::
```

### 封面横幅磁贴

```markdown
::: tile "Default 模板" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"v0.11"
无边框编辑风布局，内置实时调色板切换与侧边停靠式 AI 助手。
:::
```

## 选项与属性

| 属性 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `title` | 第 1 个位置参数 | 以粗体显示的磁贴标题。 |
| `url` / `href` / `link` | 第 2 个位置参数 | 目标跳转 URL。省略后渲染为静态无链接预览卡。外部 `https://` 链接会在新标签页打开并显示外链箭头（`↗`）。 |
| `icon` | 无 | 渲染在强调色底纹徽章中的 Lucide 图标名称。 |
| `image` / `img` / `cover` | 无 | 渲染在顶部 16:9 媒体横幅中的封面图 URL（支持 `http(s):` 或根相对路径 `/...`）。 |
| `badge` / `tag` | 无 | 可选的胶囊徽章，显示在磁贴头部右上角。 |
| `cta` | `Explore` / `Open` | 显示在卡片底部箭头旁的自定义行动链接文本。 |

## 实时示例

### 等高图标磁贴网格

::: grids
::: grid
::: tile "同步代码组" url:"/content/containers/code-group" icon:"code-2" badge:"新功能"
跨语言的标签页代码块，自动在页面切换间记住读者的偏好选择。
:::
:::
::: grid
::: tile "OpenAPI 接口参考" url:"/plugins/openapi" icon:"terminal" badge:"交互式" cta:"查看 OpenAPI"
宽屏双栏接口文档，集成同步代码示例以及支持真实/模拟请求的交互式 API 调试台。
:::
:::
:::

### 封面横幅磁贴与外链磁贴

::: grids
::: grid
::: tile "可视化文档预览" url:"/templates/default/" image:"/assets/images/docmd-preview-en.webp" badge:"模板" cta:"预览默认模板"
舒适的编辑排版间距、实时调色板切换以及零配置导航。
:::
:::
::: grid
::: tile "GitHub 上的 docmd" url:"https://github.com/docmd-io/docmd" icon:"github" badge:"开源" cta:"查看仓库"
在 GitHub 上浏览 Monorepo 源代码、版本发布说明以及社区插件。
:::
:::
:::

### 独立全宽磁贴与静态磁贴

::: tile "文件树与差异对比视图" url:"/content/containers/diff" icon:"git-compare" cta:"查看差异对比"
单独使用的磁贴会自动撑满主阅读栏宽度，无需外层再包裹网格容器。
:::

::: tile "静态预览磁贴（无链接）" icon:"layers" badge:"信息"
如果只需要一张高亮展示的特性卡片而不需要跳转行为，省略 `url` 属性即可。
:::
