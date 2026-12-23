---
title: "更新日志（Changelogs）"
description: "渲染结构化的时间线版本历史与发行日志，并自动生成锚点永久链接。"
type: container
---

`changelog` 容器可将版本历史排版为纵向时间线，包含版本徽章、自动生成的 `#changelog-<slug>` 锚点永久链接，并在每条发布记录中完整支持 Markdown 语法。

## 实时预览

::: changelog
::: log "v2.0.0 (2026-03-15)"
**重大版本发布**

构建管线现已内置增量缓存与类型化插件钩子。

- 新增 SPA 路由器，实现页面瞬时切换。
- 引入类型化的 `definePlugin()` 与 `defineTemplate()` SDK。

::: callout tip "构建提速"
多项目工作区的冷编译耗时降低了 40%。
:::
::: /log

::: log "v1.5.1 (2025-12-10)"
**安全补丁**

- 加固了 Markdown 属性中的相对 URL 净化逻辑。
- 更新了解析器依赖版本。
::: /log

::: log "v1.0.0 (2024-05-01)"
首个公开版本发布。
::: /log
::: /changelog

## 语法

```markdown
::: changelog
::: log "v2.0.0 (2026-03-15)"
发布详情、无序列表、代码块或提示框。
::: /log

::: log "v1.5.1 (2025-12-10)"
补丁摘要。
::: /log
::: /changelog
```

## 选项与属性

| 元素 | 语法 | 说明 |
| :--- | :--- | :--- |
| 外层容器 | `::: changelog` ... `::: /changelog` | 包裹完整的版本发布时间线。 |
| 版本条目 | `::: log "Version (Date)"` ... `::: /log` | 渲染带自动 `#changelog-<slug>` 永久链接的时间线徽章。 |
| 旧版条目分隔符 | `== v1.0.0 (2024-05-01)` | 为兼容早期文档格式保留的语法。 |

## 示例

### 旧版分隔符语法

```markdown
::: changelog
== v1.0.0 (2024-05-01)
首个公开版本发布。
::: /changelog
```

## 相关内容

::: grids
    ::: grid
        ::: tile "发行说明（v0.11.0）" url:"../../release-notes/0-11-0.md" icon:"package-check" description:"查阅最新的 docmd 发行说明。" /:::
    :::
    ::: grid
        ::: tile "步骤容器（Steps）" url:"./steps.md" icon:"list-ordered" description:"构建带序号与锚点链接的分步操作指南。" /:::
    :::
:::
