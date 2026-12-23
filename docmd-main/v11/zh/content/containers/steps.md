---
title: "步骤条"
description: "在 docmd 中将带编号的步骤与有序列表转化为清晰的视觉时间线与分步教程。"
---

`steps` 容器可将顺序操作步骤转化为带编号的垂直时间线，并支持悬停锚点永久链接，非常适合编写技术教程和分步操作指南。

## 容器语法

```markdown
::: steps # 外层顺序时间线起始标记
::: step [title:"步骤标题"] # 单个步骤项起始标记
步骤 1 内容（Markdown 文本、代码块、提示框、图片等）...
::: /step # 显式步骤项闭合标记

::: step [title:"步骤 2 标题"] # 第二个步骤项起始标记
步骤 2 内容...
::: /step
::: /steps # 显式时间线闭合标记
```

## 功能与支持的属性

| 参数 / 元素 | 类型 | 说明 |
| :--- | :--- | :--- |
| **步骤标题** | `"String"` \| `title:"..."` | 显示在每个时间线节点顶部的标题文本（第 1 个位置参数或 `title:"..."`）。 |
| **时间线节点** | 自动编号 | 每个 `::: step` 块都会自动递增步骤序号（1、2、3...）。 |
| **子容器** | `::: step` ... `::: /step` | 显式步骤包裹块，同时也完全兼容旧版有序列表（`1.`、`2.`）语法。 |
| **闭合标记** | `::: /steps`, `::: /step`, `:::` | 支持显式具名闭合标记或通用的 `:::` 闭合标记。 |


## 使用示例

### 基础工作流步骤

使用显式 `::: step` 容器编写清晰简洁的开发者上手流程：

```markdown
::: steps # 上手流程
::: step "初始化项目" # 步骤 1
运行 `npx @docmd/core init` 生成项目目录结构。
::: /step

::: step "编写文档内容" # 步骤 2
使用标准 Markdown 文件撰写文档。
::: /step

::: step "构建与部署" # 步骤 3
运行 `npx @docmd/core build` 编译生产环境静态产物。
::: /step
::: /steps
```

::: steps # 上手流程
::: step "初始化项目" # 步骤 1
运行 `npx @docmd/core init` 生成项目目录结构。
::: /step

::: step "编写文档内容" # 步骤 2
使用标准 Markdown 文件撰写文档。
::: /step

::: step "构建与部署" # 步骤 3
运行 `npx @docmd/core build` 编译生产环境静态产物。
::: /step
::: /steps

### 包含富文本内容的步骤

步骤内部支持嵌入代码块、提示框以及其他嵌套容器：

````markdown
::: steps # 完整部署指南
::: step "配置环境"
在 `docmd.config.json` 中定义项目选项。

::: callout info title:"IDE 提示"
使用 `defineConfig` 可为配置项开启 IDE 自动补全。
:::
::: /step

::: step "生成生产构建"
执行构建命令以生成优化后的静态站点。

```bash
npx @docmd/core build
```
::: /step

::: step "部署到托管平台"
将编译生成的 `site/` 目录发布至 S3、Cloudflare Pages 或 Vercel。
::: /step
::: /steps
````

::: steps # 完整部署指南
::: step "配置环境"
在 `docmd.config.json` 中定义项目选项。

::: callout info "IDE 提示"
使用 `defineConfig` 可为配置项开启 IDE 自动补全。
:::
::: /step

::: step "生成生产构建"
执行构建命令以生成优化后的静态站点。

```bash
npx @docmd/core build
```
::: /step

::: step "部署到托管平台"
将编译生成的 `site/` 目录发布至 S3、Cloudflare Pages 或 Vercel。
::: /step
::: /steps

## 兼容旧版有序列表语法

此前在 `::: steps` 中使用编号列表（`1.`）编写的文档无需修改即可继续正常解析：

```markdown
::: steps
1.  **配置环境**
    在 `docmd.config.json` 中定义选项。
::: /steps
```
