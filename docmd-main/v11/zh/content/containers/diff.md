---
title: "差异对比 (Diff)"
description: "在 docmd 中通过内联代码块或项目文件渲染交互式单栏/双栏代码差异视图。"
---

`diff` 容器在构建期计算确定性的逐行差异，展示增删行数统计、双侧行号，并提供客户端实时 **Unified / Split** 视图切换按钮。

## 选项与属性

| 属性 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `title:"..."` | 可选 | 顶部标题栏名称。 |
| `view:unified` \| `view:split` | `unified` | 初始视图模式；读者可随时在线切换。 |
| `before` / `after` | 无 | 项目根目录内的相对文件路径（别名 `from` / `to`）。 |
| ```` ```lang [标签] ```` | `Before` / `After` | 双栏模式下的左右列标题。 |

## 实时示例

### 单栏视图（默认）

::: diff title="docmd.config.json"
```json [v0.10]
{
  "title": "我的文档",
  "theme": {
    "name": "sky",
    "defaultMode": "light"
  }
}
```
```json [v0.11]
{
  "title": "我的文档",
  "template": "default",
  "theme": {
    "palette": "ocean",
    "appearance": "light"
  }
}
```
:::

### 双栏并排视图 (`view:split`)

::: diff title="Navigation Handler" view:split
```ts [修改前]
export function navigate(url: string) {
  window.location.href = url;
}
```
```ts [修改后]
export async function navigate(url: string) {
  if (isSameProject(url)) return swapDom(url);
  window.location.assign(url);
}
```
:::

### 真实文件对比 (`before` 与 `after`)

::: diff before="assets/snippets/v10-theme.json" after="assets/snippets/v11-theme.json" title="v10-theme.json -> v11-theme.json" /:::

::: callout info "项目根目录安全边界" icon:shield-check
基于文件的差异对比会使用 `realpathSync` 严格校验路径位于项目根目录内，并阻止读取敏感文件（`.env`、私钥、`.git`、`package.json` 及 `docmd.config.*`）。
:::
