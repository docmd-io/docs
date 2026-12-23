---
title: "高级 Markdown 语法"
description: "在 docmd 中使用任务列表、Emoji 短代码、自定义元素属性、脚注、定义列表以及全局缩写。"
type: reference
---

在标准 CommonMark 与表格之上，`docmd` 内置了 GitHub Flavored Markdown 扩展以及安全的元素属性块，让你无需回退到原始 HTML 即可丰富技术文档的表达力。

## 任务列表

使用 `[ ]` 和 `[x]` 记录检查清单与迁移步骤：

```markdown
- [x] 运行 `docmd build`
- [x] 使用 `docmd doctor` 验证构建产物
- [ ] 发布静态 `site/` 目录
```

- [x] 运行 `docmd build`
- [x] 使用 `docmd doctor` 验证构建产物
- [ ] 发布静态 `site/` 目录

## 行内 Emoji 短代码

标准 Emoji 短代码可直接在正文中渲染：

```markdown
快速发布文档 :rocket: 告别臃肿的运行时开销 :sparkles:
```

快速发布文档 :rocket: 告别臃肿的运行时开销 :sparkles:

如果希望界面图标更加清晰，并能自动继承文字颜色和字号，建议使用 [图标容器](../containers/icons.md)。

## 自定义元素属性

使用 `{ }` 语法为标题、图片和链接附加标识符、样式类或无障碍属性。出于安全考量，`docmd` 允许使用 `id`、`class`、`target`、`rel`、`title`、`alt`、`width`、`height`、`loading`、`decoding`、`data-*` 和 `aria-*` 属性。

### 元素标识符

为任意标题显式指定锚点 ID：

```markdown
## 性能基准测试 {#benchmarks-2026}
```

### CSS 工具类

直接在 Markdown 中应用样式类：

```markdown
![居中图表](/assets/diagram.webp){.size-medium .align-centre}
```

### 按钮样式的链接

通过 `.docmd-button` 将任意标准 Markdown 链接渲染为按钮样式：

```markdown
[下载最新版本](#download){.docmd-button}
```

## 脚注

在正文任意位置添加引用或补充注释，`docmd` 会自动在页面底部汇总并编号：

```markdown
构建流水线会将增量指纹写入 `.docmd/` 目录。[^1]

[^1]: 删除 `.docmd/` 或传入 `--no-cache` 即可强制执行完整的冷重建。
```

构建流水线会将增量指纹写入 `.docmd/` 目录。[^1]

[^1]: 删除 `.docmd/` 或传入 `--no-cache` 即可强制执行完整的冷重建。

## 定义列表

使用冒号开头的定义行来排版术语表或简短的属性解释：

```markdown
Frontmatter
: 声明在 Markdown 文件顶部 `---` 分隔线之间的 YAML 元数据。

Workspace
: 多项目根目录配置，可将多个子站点统一编译至同一个输出目录。
```

Frontmatter
: 声明在 Markdown 文件顶部 `---` 分隔线之间的 YAML 元数据。

Workspace
: 多项目根目录配置，可将多个子站点统一编译至同一个输出目录。

## 全局缩写

在页面任意位置定义一次缩写，文中每次出现该词都会自动渲染为带悬停提示的无障碍 `<abbr>` 标签：

```markdown
*[SPA]: Single Page Application
docmd 路由器可以在纯静态 HTML 之上提供 SPA 级别的阅读体验。
```

*[SPA]: Single Page Application
docmd 路由器可以在纯静态 HTML 之上提供 SPA 级别的阅读体验。

## 相关文档

::: grids
    ::: grid
        ::: tile "容器组件目录" url:"../containers/index.md" icon:"blocks" description:"浏览全部内置的结构化 Markdown 容器。" /:::
    :::
    ::: grid
        ::: tile "MDX 组件" url:"../mdx.md" icon:"component" description:"在 .md 和 .mdx 文件中编写 JSX 组件与沙箱表达式。" /:::
    :::
:::
