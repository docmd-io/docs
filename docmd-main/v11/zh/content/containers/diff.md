---
title: "差异对比视图"
description: "基于内联围栏代码块或项目文件渲染统一视图与分栏视图的逐行代码差异，并支持交互式视图切换。"
type: container
---

`diff` 容器会在构建时进行确定性的逐行差异计算，渲染增删行数统计、行号，并提供客户端交互式的 **Unified / Split** 视图切换。

## 实时预览

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "My Docs",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "My Docs",
  "template": "default",
  "theme": {
    "palette": "indigo",
    "appearance": "system"
  }
}
```
:::

## 语法

### 内联代码块

在 `::: diff` 内部放置两个围栏代码块（第一个为 **修改前（Before）**，第二个为 **修改后（After）**）：

````markdown
::: diff title="docmd.config.json" view:unified
```json [Before]
{ "theme": { "name": "sky" } }
```
```json [After]
{ "template": "default", "theme": { "palette": "indigo" } }
```
:::
````

### 基于文件的差异对比

使用 `before` 和 `after`（别名为 `from` 和 `to`）配合规范的 `/:::` 自闭合语法，可直接对比项目根目录下的两个文件：

```markdown
::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="主题配置迁移" /:::
```

## 选项与属性

| 属性 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `title:"..."` | 可选 | 显示在顶部栏的标题（也支持位置参数的引号字符串）。 |
| `view:unified` \| `view:split` | `unified` | 设置初始视图模式，读者可在页面上自由切换。 |
| `before` / `after` | 无 | 用于文件对比模式的项目根目录相对路径（别名 `from` / `to`）。 |
| `beforeLabel` / `afterLabel` | `Before` / `After` | 自定义左右面板标签（也可在内联代码围栏上使用 `[Label]` 指定）。 |

## 示例

### 并排分栏视图

::: diff title="Navigation Handler" view:split
```ts [Before]
export function navigate(url: string) {
  window.location.href = url;
}
```
```ts [After]
export async function navigate(url: string) {
  if (isSameProject(url)) return swapDom(url);
  window.location.assign(url);
}
```
:::

### 基于文件的差异对比

下面的差异视图会在构建时直接读取仓库中的两个真实 JSON 文件：

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "项目根目录安全限制" icon:shield-check
基于文件的差异对比会使用 `realpathSync` 针对项目根目录解析符号链接，并自动阻止读取敏感文件（`.env`、私钥文件、`.git`、`package.json` 以及 `docmd.config.*`）。
:::

## 相关文档

::: grids
    ::: grid
        ::: tile "代码组" url:"./code-group.md" icon:"folder-code" description:"在标签页中同步展示多语言代码块。" /:::
    :::
    ::: grid
        ::: tile "代码块" url:"../syntax/code.md" icon:"code" description:"了解标准语法高亮与围栏代码块标题。" /:::
    :::
:::
