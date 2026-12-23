---
title: "内置变量"
description: "docmd 在构建与运行时自动提供的零配置内置变量完整参考。"
---

`docmd` 在每次构建时都会自动注册一组丰富的内置变量。这些变量无需任何配置，可立即用于 Markdown 正文、模板横幅、页脚版权文案以及元标签中。

## 系统与构建变量

| 变量 | 别名 | 示例值 | 说明 |
| :--- | :--- | :--- | :--- |
| `docmd.version` | `DOCMD_VERSION` | `0.11.0` | 当前执行构建的 `docmd` 编译器版本号。 |
| `docmd.buildYear` | `BUILD_YEAR` | `2026` | 构建文档时的四位公历年份。 |
| `docmd.buildDate` | `BUILD_DATE` | `2026-10-31` | 构建时的 ISO 日期（YYYY-MM-DD）。 |
| `docmd.buildTime` | `BUILD_TIME` | `2026-10-31T10:50:00Z` | 构建时的完整 ISO 8601 UTC 时间戳。 |

::: callout info "实时系统变量" icon:sparkles
以下变量在当前文档构建中实时渲染输出：
- **编译器版本：** `v{{ docmd.version }}`
- **构建年份：** `{{ docmd.buildYear }}`
- **构建时间戳：** `{{ docmd.buildTime }}`
:::

### 页脚中的动态版权年份

在 `docmd.config.json` 中使用 `\{{ docmd.buildYear }}`，即可在每次部署时自动保持版权年份为最新：

```json
{
  "footer": {
    "copyright": "Copyright © \{{ docmd.buildYear }} Acme Technologies, Inc. All rights reserved."
  }
}
```

## Git 与仓库元数据

在 Git 仓库中运行时，`docmd` 会自动读取仓库元数据并提供以下版本控制变量：

| 变量 | 别名 | 示例值 | 说明 |
| :--- | :--- | :--- | :--- |
| `docmd.gitCommit` | `git.commit`、`GIT_COMMIT` | `7a9b1c2` | 当前 Git 提交的 7 位短 SHA 哈希。 |
| `docmd.gitBranch` | `git.branch`、`GIT_BRANCH` | `main` | 当前所处的 Git 分支名称。 |

### 在 Markdown 中展示提交信息

在 Markdown 中使用变量语法引用仓库提交详情：

```markdown
> 本文档基于 `\{{ docmd.gitBranch }}` 分支的提交 `\{{ docmd.gitCommit }}` 于 \{{ docmd.buildDate }} 生成。
```

::: callout info "实时 Git 元数据" icon:git-branch
本页面基于 `{{ docmd.gitBranch || 'main' }}` 分支的提交 `{{ docmd.gitCommit || 'HEAD' }}` 于 {{ docmd.buildDate }} 编译生成。
:::

## 站点与页面上下文变量

`docmd` 暴露了反映当前项目配置和当前渲染页面的上下文变量：

| 变量 | 示例值 | 说明 |
| :--- | :--- | :--- |
| `site.title` | `docmd docs` | 在 `docmd.config.json` 中配置的站点标题。 |
| `site.base` | `/` | 配置的基础 URL 路径。 |
| `page.title` | `Built-in Variables Reference` | 当前页面标题（来自 frontmatter 或首个 `#` 一级标题）。 |
| `page.slug` | `variables/built-in-variables` | 当前页面不含文件扩展名的相对 URL 路径（slug）。 |
| `page.path` | `variables/built-in-variables.md` | 当前页面对应的源 Markdown 文件相对路径。 |

### 动态页面头部上下文

```markdown
# 欢迎访问 \{{ site.title }}

你正在阅读 **\{{ page.title }}**（`\{{ page.slug }}`）。
```

::: card "当前页面上下文" icon:file-text
- **页面标题：** {{ page.title }}
- **页面 Slug：** `{{ page.slug }}`
- **页面文件路径：** `{{ page.path }}`
- **站点标题：** {{ site.title }}
- **站点基础路径：** `{{ site.base || '/' }}`
:::

::: callout tip "配置字段插值" icon:lightbulb
所有内置变量同样可用于配置字段（如 `layout.banners.top.content` 和 `footer.copyright`），并在预渲染编译阶段完成解析替换。
:::
