---
title: "Markdown 语法"
description: "docmd 原生支持的标准 CommonMark 与 GitHub Flavored Markdown 语法，包括交互式表格灯箱放大功能。"
type: reference
---

`docmd` 开箱即支持标准的 CommonMark 和 GitHub Flavored Markdown（GFM）语法。所有基础排版元素都会被编译为整洁、语义化的 HTML，既能在所有模板中清晰呈现，也能准确无误地提取到 `llms.txt` 中。

## 基础排版元素

| 样式 | 语法 | 渲染效果 |
| :--- | :--- | :--- |
| 粗体 | `**粗体文本**` | **粗体文本** |
| 斜体 | `*斜体文本*` | *斜体文本* |
| 删除线 | `~~已删除~~` | ~~已删除~~ |
| 行内代码 | `` `docmd build` `` | `docmd build` |
| 键盘按键 | `<kbd>⌘</kbd> + <kbd>K</kbd>` | <kbd>⌘</kbd> + <kbd>K</kbd> |

## 标题层级

Frontmatter 中的 `title` 会自动渲染为页面的 `H1` 主标题。正文各章节建议从 `##`（`H2`）开始，子章节使用 `###`（`H3`）。`H2` 至 `H4` 标题会自动生成右侧的页面目录大纲（TOC）。

```markdown
## 主要章节

### 子章节

#### 补充说明
```

保持标题简洁、表意明确，尽量避免在标题中嵌入代码块，这样右侧目录大纲会更加清晰易读。

## 列表

标准的无序列表和有序列表均支持多级嵌套以及内嵌代码块：

```markdown
- 第一项
  - 嵌套细节
- 第二项

1. 运行 `docmd build`
2. 使用 `docmd doctor` 检查站点
```

## 引用块

在行首添加 `>` 即可创建引用或简短的编者按：

> 当文档与它所描述的代码放在一起时，维护起来是最轻松的。

如需结构化的提示区块（`info`、`tip`、`warning`、`danger`），请使用 [提示框容器](../containers/callouts.md)。

## 表格

GFM 管道表格支持左对齐（`:---`）、居中对齐（`:---:`）和右对齐（`---:`）：

```markdown
| 引擎 | 运行时 | 默认启用 |
| :--- | :--- | :---: |
| `js` | Node.js 内置实现 | 是 |
| `rust` | NAPI-RS 原生二进制 | 否 |
| `python` | Python 3.8+ 工作进程 | 否 |
```

### 交互式表格灯箱

宽表格会自动包裹在支持横向滚动的容器中，并显示展开按钮。点击展开按钮可在全屏视口模态框中查看表格，让读者轻松浏览密集的数据矩阵而不必局限于窄栏横向滚动。

## 原始 HTML 集成

默认情况下，Markdown 中可以直接编写标准 HTML 块（`security.html: "allow"`）。你也可以通过 [安全配置](../../configuration/security.md) 在全站范围内收紧或剥离原始 HTML。

## 相关文档

::: grids
    ::: grid
        ::: tile "代码块" url:"./code.md" icon:"code" description:"语法高亮、文件标题栏以及一键复制按钮。" /:::
    :::
    ::: grid
        ::: tile "图片" url:"./images.md" icon:"image" description:"尺寸缩放、对齐方式、阴影边框、画廊与灯箱预览。" /:::
    :::
    ::: grid
        ::: tile "链接与引用" url:"./linking.md" icon:"link" description:"URL 规范化、章节锚点、external: 与 raw: 前缀用法。" /:::
    :::
    ::: grid
        ::: tile "高级语法" url:"./advanced.md" icon:"sparkles" description:"任务列表、元素属性、脚注与全局缩写。" /:::
    :::
:::
