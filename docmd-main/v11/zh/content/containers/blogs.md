---
title: "博客与文章列表"
description: "使用 ::: blogs 在任意页面中嵌入支持动态筛选与分页的文章卡片网格或编排列表。"
---

`::: blogs` 容器（别名 `::: articles`）会在构建期检索站点中的全部文章，并将其渲染为响应式预览卡片网格或简洁的编辑风列表，同时自带客户端交互式标签筛选和分页功能。

## 快速用法

```markdown
::: blogs view:grid limit:6 cols:2 filter:true /:::
```

## 实时网格预览

以下是一个实时 `::: blogs` 容器，直接拉取本站 `/blog/` 目录下的文章：

::: blogs view:grid limit:4 cols:2 filter:true /:::

## 实时列表预览

切换至 `view:list` 可展示紧凑的更新日志或文章归档列表，还可按指定标签进行预筛选：

```markdown
::: blogs view:list limit:3 tags:"AI" filter:false /:::
```

::: blogs view:list limit:3 tags:"AI" filter:false /:::

## 配置选项

| 属性 | 可选值 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `view` | `grid` \| `list` | `grid` | 渲染为预览卡片网格（`grid`）或简洁的编辑列表行（`list`）。 |
| `cols` | `2` \| `3` | `2` | `grid` 模式下的列数（在小屏幕上自动响应式适配）。 |
| `limit` | `number` | `6` | 每页显示的文章数（设为 `0` 可关闭分页并显示全部）。 |
| `filter` | `true` \| `false` | `true` | 当存在 2 个及以上标签时，在列表上方显示交互式标签筛选芯片。 |
| `tags` | `"AI,Release"` | *（全部）* | 预筛选集合，仅保留匹配所列任意标签的文章。 |
| `dir` | `"/blog"` | *（全部）* | 将文章收集范围限定在指定目录前缀内。 |
| `sort` | `newest` \| `oldest` \| `title` | `newest` | 依据 frontmatter `date` 或 `title` 控制排序方式。 |
| `show` | `"image,date,author,tags,excerpt,readingTime"` | *（全部）* | 显式指定卡片上要展示的元数据字段。 |
| `hide` | `"image,author"` | *（无）* | 隐藏指定字段，无需重写完整的 `show` 列表。 |
| `featured` | `true` \| `false` | `false` | 仅展示 frontmatter 中设置了 `featured: true` 的精选文章。 |
| `empty` | `"暂无文章。"` | *（默认）* | 当匹配文章数为零时展示的自定义占位提示文案。 |

::: callout tip "哪些页面会被自动收录？" icon:sparkles
`::: blogs` 会自动收集所有设置了 `layout: article`（或 `layout: blog`）以及位于 `/blog/` 或 `/articles/` 目录下的非草稿页面。在 frontmatter 中设置 `draft: true` 或 `listed: false` 可将某页面排除在列表之外。
:::
