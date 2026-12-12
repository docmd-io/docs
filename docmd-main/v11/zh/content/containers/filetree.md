---
title: "文件树 (Filetree)"
description: "通过缩进的 Markdown 列表渲染清晰的目录与文件结构树。"
---

`filetree` 容器可将标准缩进的 Markdown 列表转换为带文件夹/文件图标、层级引导线、高亮条目和右对齐注释的视觉目录树。

## 容器语法

```markdown
::: filetree "项目结构"
- docs/ # 文档根目录
  - **index.md** # 首页（高亮）
  - guides/
    - quickstart.md
    - configuration.md
  - ... # 更多文件
- assets/
  - logo.svg
- docmd.config.json # 站点配置
:::
```

## 实时示例

::: filetree "工作区结构"
- docs/ # Markdown 源文件
  - **index.md** # 入口页面
  - content/
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
  - ... # 更多页面
- assets/
  - logo.svg
- docmd.config.json # 配置文件
:::
