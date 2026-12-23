---
title: "文件树"
description: "在 docmd 中直接将缩进的 Markdown 列表渲染为清晰的目录与项目文件树。"
---

`filetree` 容器可将标准的缩进 Markdown 列表转换为可视化的项目目录结构，自动附带文件夹、代码和文档图标、缩进参考线、高亮条目以及右侧对齐的注释说明。

## 容器语法

```markdown
::: filetree "项目结构"
- docs/ # 文档根目录
  - **index.md** # 首页（高亮显示）
  - guides/
    - quickstart.md
    - configuration.md
  - ... # 其他文件
- assets/
  - logo.svg
- docmd.config.json # 站点配置文件
:::
```

## 选项与格式规则

| 写法 / 选项 | 渲染效果 |
| :--- | :--- |
| `::: filetree "Title"` | 可选的带标题顶部栏（省略标题则渲染为无边框极简文件树）。 |
| 末尾带 `/` 或包含子项 | 渲染为带有着色文件夹图标的目录节点。 |
| 代码扩展名（`.ts`、`.js`、`.json`、`.rs`、`.py`、`.yml`、`.css` 等） | 使用专用的代码文件图标渲染。 |
| `**name**` 或 `*name*` | 使用当前模板的强调色高亮该行（文件和文件夹均适用）。 |
| `# comment` | 在该行右侧渲染对齐的浅色注释。 |
| `...` | 渲染为柔和的省略号行，用于表示已省略的同级文件。 |

## 实时示例

### 带标题、高亮与注释的项目目录树

::: filetree "工作区结构"
- docs/ # Markdown 源文件
  - **index.md** # 入口页面
  - **content/** # 高亮文件夹
    - frontmatter.md
    - containers/
      - code-group.md
      - diff.md
      - colors.md
  - ... # 更多页面
- assets/
  - logo.svg
- scripts/
  - build.ts # TypeScript 构建脚本
- docmd.config.json # 配置清单
:::

### 极简无标题目录树

::: filetree
- src/
  - index.ts
  - **router.ts** # 主入口文件
- package.json
- README.md
:::
