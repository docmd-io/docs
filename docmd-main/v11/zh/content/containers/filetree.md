---
title: "文件树 (Filetree)"
description: "通过缩进 Markdown 列表在 docmd 中渲染清晰的目录与项目文件树。"
---

`filetree` 容器将标准缩进 Markdown 列表渲染为带文件夹、代码与文档图标、缩进参考线、高亮条目和右对齐注释的可视化项目结构树。

## 语法与格式规则

| 语法 / 选项 | 渲染效果 |
| :--- | :--- |
| `::: filetree "标题"` | 可选顶部标题栏（省略标题可获得极简文件树）。 |
| 以 `/` 结尾或包含子项 | 渲染为目录及文件夹图标。 |
| 代码后缀（`.ts`、`.js`、`.json`、`.rs`、`.py`、`.css`） | 自动匹配代码文件图标。 |
| `**名称**` 或 `*名称*` | 使用当前模板强调色高亮整行（支持文件与目录）。 |
| `# 注释` | 在行尾右对齐显示浅色注释说明。 |
| `...` | 渲染省略号占位行，表示更多未列出文件。 |

## 实时示例

### 带标题与高亮注释的目录树

::: filetree "工作区结构"
- docs/ # Markdown 源文件
  - **index.md** # 首页入口
  - **content/** # 高亮目录
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
      - colors.md
  - ... # 更多文档页面
- assets/
  - logo.svg
- scripts/
  - build.ts # TypeScript 脚本
- docmd.config.json # 站点配置清单
:::

### 极简无标题文件树

::: filetree
- src/
  - index.ts
  - **router.ts** # 主入口文件
- package.json
- README.md
:::
