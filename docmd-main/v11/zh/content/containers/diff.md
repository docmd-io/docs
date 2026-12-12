---
title: "差异对比 (Diff)"
description: "在 docmd 中从内联代码块或项目文件渲染交互式单栏/双栏代码差异视图。"
---

`diff` 容器在构建期执行确定性的逐行差异计算，自动渲染新增/删除统计、行号以及前端 **Unified / Split** 视图切换按钮。

## 容器语法

### 内联代码块对比

````markdown
::: diff title="docmd.config.json" [view:split]
```json [旧版]
{ "theme": { "name": "sky" } }
```
```json [新版]
{ "template": "default", "theme": { "palette": "ocean" } }
```
:::
````

### 本地文件对比

```markdown
::: diff before="./examples/v10.config.json" after="./examples/v11.config.json" title="配置迁移" /:::
```

## 属性说明

| 属性 | 说明 |
| :--- | :--- |
| `title:"..."` | 可选标题，显示在 Diff 头部栏中。 |
| `before` / `after` | 项目根目录内的相对文件路径（别名：`from` / `to`）。 |
| `view:unified` \| `view:split` | 初始视图模式（默认为 `unified`）。 |

## 实时示例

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

::: callout info "项目根目录安全边界" icon:shield-check
基于文件的 Diff 严格通过 `realpathSync` 校验路径边界，并拦截 `.env`、私钥、`.git`、`package.json` 及 `docmd.config.*` 等敏感文件。
:::
