---
title: "链接与引用"
description: "编写带自动 URL 规范化的相对 Markdown 链接，支持章节锚点、新标签页外链以及跳过处理的原始资源链接。"
type: reference
---

`docmd` 会在构建时自动规范化站内 Markdown 链接。直接使用相对路径链接到 `.md` 源文件，即可同时保证链接在本地编辑器和编译后的站点中都有效。

## URL 规范化规则

编译器会将 Markdown 正文、按钮、标签以及 `navigation.json` 中的相对目标重写为规范的目录路由：

| 输入路径 | 编译后 URL | 规则 |
| :--- | :--- | :--- |
| `overview.md` | `overview/` | 移除 `.md` 后缀并追加 `/` |
| `overview` | `overview/` | 追加末尾 `/` |
| `overview/` | `overview/` | 保持规范目录路径不变 |
| `release-1.0.md` | `release-1.0/` | 保留文件名中的点号 |
| `localisation/index.md` | `localisation/` | 移除 `index` 解析为目录根路径 |
| `../index.md` | `../` | 解析为上级目录根路径 |
| `overview.md#settings` | `overview/#settings` | 保留哈希锚点片段 |
| `api.md?tab=curl` | `api/?tab=curl` | 保留查询参数 |
| `https://example.com` | `https://example.com` | 外部 URL 保持原样 |

## 站内文档链接

基于当前文件的位置编写相对文件系统路径：

| 目标位置 | 语法示例 |
| :--- | :--- |
| 同级页面 | `[代码块](./code.md)` |
| 子目录页面 | `[API 参考](../../layouts/reference.md)` |
| 目录首页 | `[本地化](../../configuration/localisation/index.md)` |
| 上级目录 | `[Frontmatter](../frontmatter.md)` |
| 带查询参数的页面 | `[安装指南](../../getting-started/installation.md?tab=pnpm)` |

## 章节锚点链接

使用 `#` 片段跳转到当前页面或其他页面的指定标题：

```markdown
[跳转到协议与资源路径](#protocols-and-asset-paths)
[CLI 参数选项](../../reference/cli-commands.md#global-options)
```

::: callout tip "嵌套标题 ID 与 GitHub 标题 ID" icon:hash
默认情况下（`markdown.headingIds: "nested"`），标题锚点会包含上级标题前缀以避免冲突（例如 `#setup-configuration`）。在 `docmd.config.json` 中设置 `"markdown": { "headingIds": "github" }`，或在 Frontmatter 中设置 `headingIds: github`，即可切换为扁平的 GitHub 风格锚点。
:::

## 新标签页外部链接

在任意 URL 前加上 `external:` 前缀即可渲染为 `target="_blank" rel="noopener noreferrer"`，最终输出的 `href` 中会自动移除 `external:` 前缀：

```markdown
[GitHub 仓库](external:https://github.com/docmd-io/docmd)
[在新标签页中打开指南](external:../../configuration/index.md)
```

## 原始未处理资源链接

在目标路径前加上 `raw:` 前缀可以绕过 URL 规范化，适合直接链接到可供下载的源文件或清单文件：

```markdown
[下载 Schema](raw:schema/docmd.schema.json)
```

## 容器与导航中的链接

行内容器（`::: button`、`::: tag`、`::: icon`）同样支持相对路径、`external:` 以及 `raw:` 前缀：

```markdown
::: button "快速开始" url:"../../getting-started/quick-start.md" icon:"rocket" /:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"github" /:::
::: tag "v0.11.0" url:"../../release-notes/0-11-0.md" color:"success" /:::
```

在 `navigation.json` 中，只需为需要在新标签页打开的条目设置 `"external": true`：

```json "navigation.json"
[
  { "title": "配置说明", "path": "/configuration/" },
  { "title": "GitHub", "path": "https://github.com/docmd-io/docmd", "external": true }
]
```

## 协议与资源路径 {#protocols-and-asset-paths}

标准协议和静态根路径会原样透传：

- **HTTPS 链接**：`[docmd 官网](https://docmd.io)` 默认在当前标签页打开，除非带有 `external:` 前缀。
- **邮件链接**：`[联系支持](mailto:help@docmd.io)` 会调用读者的默认邮件客户端。
- **静态资源**：`[下载压缩包](/assets/release.zip)` 会跳过 Markdown 路由重写。

::: callout tip "使用具描述性的锚文本" icon:sparkles
请使用清晰表意的链接文字（例如 `[配置 PWA 缓存](../../plugins/pwa.md)`），避免使用笼统的“点击这里”。具描述性的锚文本不仅能提升屏幕阅读器的导航体验，也能为 `llms.txt` 和 OKF 知识包提供更清晰的图谱关联边。
:::

## 相关文档

::: grids
    ::: grid
        ::: tile "按钮容器" url:"../containers/buttons.md" icon:"mouse-pointer-click" description:"将站内或外部链接渲染为醒目的操作按钮。" /:::
    :::
    ::: grid
        ::: tile "Doctor 与链接校验" url:"../../reference/doctor.md" icon:"shield-check" description:"在部署前自动检测失效的站内链接与无效资源引用。" /:::
    :::
:::
