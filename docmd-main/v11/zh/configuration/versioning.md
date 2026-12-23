---
title: "版本管理"
description: "通过粘性路径切换、状态徽章以及单版本横幅或布局覆写，同时发布多个版本的文档。"
type: guide
---

在 `docmd.config.json` 中配置 `versions`，即可在单次构建中同时发布多个文档版本。当前活跃版本会编译至站点根目录（`/`），历史版本或预览版本编译至 `/{id}/`，且在切换版本时只要目标页面存在，读者就会停留在相同的页面路径上。

## 目录组织

::: filetree "多版本文档"
my-project/
  docs/ # 当前活跃版本（current）
  docs-v1/ # 历史版本
  **docmd.config.json**
:::

## 最小化配置

```json "docmd.config.json"
{
  "versions": {
    "current": "v2",
    "position": "sidebar-top",
    "all": [
      { "id": "v2", "dir": "docs", "label": "v2.0", "tag": "latest" },
      { "id": "v1", "dir": "docs-v1", "label": "v1.x", "tag": { "text": "LTS", "color": "amber" } }
    ]
  }
}
```

## 选项参考

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `versions.current` | `string` | 首个条目的 `id` | 编译至根路径 `/` 以获得规范 SEO 路由的主版本。 |
| `versions.position` | `string` | `"sidebar-top"` | 切换器摆放位置（`"sidebar-top"`、`"sidebar-bottom"`，在 Summer/Classic 模板中还支持 `"header"`）。 |
| `versions.all` | `Version[]` | 必填 | 按顺序排列的版本定义列表（别名 `list`）。 |

### 版本条目字段

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 必填 | 简短且 URL 安全的版本标识符（例如 `v2`、`11`、`beta`）。 |
| `dir` | `string` | `"docs-<id>"` | 该版本对应的源文档目录路径。 |
| `label` | `string` | 同 `id` | 在版本切换器下拉列表中展示的名称。 |
| `tag` | `string \| object` | `undefined` | 状态徽章（例如 `"beta"`、`"LTS"` 或 `{ "text": "beta", "color": "blue" }`；别名 `badge`）。 |
| `navigation` | `NavItem[]` | 本地 `navigation.json` | 可选的单版本侧边栏导航覆写。 |
| `banners` / `layout` | `object` | 根级默认值 | 可选的单版本公告横幅（例如旧版本过时提示）或布局覆写。 |

## 核心特性

- **根路径 SEO 路由**：`current` 版本部署在 `/`，其余非当前版本部署在 `/{id}/`。
- **粘性路由切换**：在 `v2` 的 `/getting-started/` 页面切换至 `v1` 时，若对应页面存在，将直接跳转至 `/v1/getting-started/`。
- **同排切换器自适应紧凑模式**：当 `sidebar-top` 同一行中带有 `tag` 徽章的版本下拉框与语言切换器并排显示时，水平空间受限时语言切换器会自动折叠为翻译图标。
- **单版本公告横幅**：为历史版本配置 `banners.top`，提醒读者正在查阅归档文档，并提供直达 `/` 最新版的链接。

## 相关内容

::: grids
    ::: grid
        ::: tile "多语言本地化" url:"./localisation/index.md" icon:"languages" description:"将版本管理与多语言路由组合使用（/{locale}/{version}/）。" /:::
    :::
    ::: grid
        ::: tile "站点横幅" url:"./site-banner.md" icon:"megaphone" description:"为归档历史版本展示版本过时提醒横幅。" /:::
    :::
:::
