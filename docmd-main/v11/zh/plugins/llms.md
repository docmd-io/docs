---
title: "LLM 上下文插件"
description: "在每次 docmd 构建时自动生成 llms.txt、llms-full.txt 和 llms.json，让 ChatGPT、Claude、Cursor 和 Perplexity 高效摄取干净的 Markdown 文档。"
---

`docmd` 通过内置的 `@docmd/plugin-llms` 插件（**默认启用**，无需任何配置），在每次构建时都会在编译输出目录 `site/` 根路径下自动生成 `/llms.txt`、`/llms-full.txt` 和 `/llms.json`。在 `docmd.config.json` 中设置顶层 [`url`](../configuration/index.md) 后，输出文件将包含标准的绝对规范 URL，便于 AI 搜索引擎、Cursor、Claude 和 ChatGPT 索引与读取。

## 生成的输出产物

站点编译完成后，构建输出根目录会包含三个文件：

* `llms.txt`：结构化文档概览，列出各页面标题、描述与规范 URL。
* `llms-full.txt`：完整文档上下文，在每个条目后附带原始 Markdown 正文内容。
* `llms.json`：机器可读的 JSON 清单，包含类型化元数据（标题、URL、描述、优先级）。

页面 `<head>` 头部也会自动注入用于自动发现的 `<link>` 标签。

## 配置选项

在 `docmd.config.json` 中配置 LLM 上下文生成参数：

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | 启用或禁用 LLM 上下文文件生成。 |
| `fullContext` | `boolean` | `true` | 生成包含完整 Markdown 正文的 `llms-full.txt`。 |
| `maxTokenLimit` | `number` | `null` | 可选的上下文包字符/Token 上限。 |
| `i18n` | `boolean` | `false` | 在默认文件之外，为每种语言额外输出独立文件（`llms.<locale>.txt`）。 |

### 全局配置示例

```json "docmd.config.json"
{
  "url": "https://docs.docmd.io",
  "plugins": {
    "llms": {
      "fullContext": true,
      "i18n": false
    }
  }
}
```

## 默认语言行为

默认情况下，插件会为**默认语言**生成不带后缀的文件（`llms.txt`、`llms-full.txt`、`llms.json`），以保持与各类读取标准根路径文件名的 AI 工具兼容。

对于单语言站点，仅生成这一组根文件；对于多语言站点，默认语言的内容会输出在不带后缀的根路径中。

## 多语言上下文包

如需为其他语言生成专属上下文文件，将 `i18n` 设为 `true`：

```json "docmd.config.json"
{
  "plugins": {
    "llms": {
      "i18n": true
    }
  }
}
```

启用后，构建产物将包含：

```text
site/llms.txt  # 默认语言（无后缀）
site/llms-full.txt  # 默认语言（无后缀）
site/llms.json  # 默认语言（无后缀）
site/llms.de.txt  # 德语（带后缀）
site/llms-full.de.txt  # 德语（带后缀）
site/llms.zh.txt  # 中文（带后缀）
site/llms-full.zh.txt  # 中文（带后缀）
```

默认语言仍保留无后缀路径，确保外部集成继续顺畅工作。

## 安全与内容净化

所有用户可控的字符串（标题与描述）在写入输出文件前都会经过严格净化：

* **链接完整性保护**：对页面标题中的 Markdown 控制字符（`` ` ``、`[`、`]`、换行符）进行转义，避免破坏 `[title]\(target-path\)` 语法。
* **CSV/电子表格注入防御**：对以 `=`、`+`、`-` 或 `@` 开头的字符串自动前置单引号（`'`），防止公式注入执行。

## 排除特定页面

如果想将内部备忘、草稿页面或安全敏感文档从 AI 上下文文件中排除，请在[页面 Frontmatter](../content/frontmatter.md) 中设置 `llms: false`：

```yaml
---
title: "Internal Release Checklist"
llms: false # 将此页面从 llms.txt 和 llms-full.txt 中排除
---
```

被排除的页面在常规 HTML 输出与本地站内搜索中仍然正常可见。

::: callout tip "结构化知识图谱" icon:cpu
如果需要结构更丰富的 AI 上下文图谱包（包含类型化概念图谱与节点可视化），可以将本插件与 [OKF 知识包插件](./okf.md) 搭配使用。
:::
