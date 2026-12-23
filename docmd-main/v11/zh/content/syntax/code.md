---
title: "代码块与语法高亮"
description: "借助 lite-hl 渲染带文件名标题、清晰行排布和一键复制按钮的语法高亮围栏代码块。"
type: reference
---

`docmd` 使用 `lite-hl` 在构建时完成围栏代码块的语法高亮，无需加载任何客户端 JavaScript 即可实现代码着色。不包含代码块的页面会自动跳过高亮样式表的加载。

## 语法高亮

在起始的三个反引号后紧跟语言标识符即可启用语法高亮：

````markdown
```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```
````

```typescript
async function build(configPath: string): Promise<void> {
  await compileSite(configPath);
}
```

建议始终显式声明语言标签，避免留空，这样 `lite-hl` 和 `llms.txt` 都能准确识别代码语义与分词结构。

## 代码块标题

在语言标识符后添加双引号包裹的文件名，即可在代码块顶部显示标题栏：

````markdown
```json "docmd.config.json"
{
  "title": "My Documentation",
  "src": "docs"
}
```
````

```json "docmd.config.json"
{
  "title": "My Documentation",
  "src": "docs"
}
```

## 支持的语言

`lite-hl` 开箱即支持主流的编程、Web、Shell 与数据格式语言：

- **编程语言**：`javascript`、`typescript`、`python`、`rust`、`go`、`ruby`、`csharp`、`c`、`cpp`、`java`、`php`、`swift`、`kotlin`
- **Web 与标记语言**：`html`、`css`、`scss`、`xml`、`markdown`、`jsx`、`tsx`
- **数据与 Shell**：`json`、`jsonc`、`yaml`、`toml`、`bash`、`sh`、`powershell`、`dockerfile`、`sql`、`graphql`、`diff`
- **图表与规范**：`mermaid`、`openapi`

## 复制按钮与高亮主题

代码复制按钮默认开启（`copyCode: true` 或 `layout.copyCode: true`）。如需全局关闭语法高亮，可在 `docmd.config.json` 中设置 `theme.codeHighlight: false`。

## 相关文档

::: grids
    ::: grid
        ::: tile "代码组" url:"../containers/code-group.md" icon:"folder-code" description:"创建同步切换的多语言与包管理器代码标签页。" /:::
    :::
    ::: grid
        ::: tile "差异对比视图" url:"../containers/diff.md" icon:"git-compare" description:"展示内联代码或项目文件的统一视图与分栏差异对比。" /:::
    :::
    ::: grid
        ::: tile "交互式演练场" url:"../containers/playground.md" icon:"play" description:"将 JS、HTML 和 CSS 代码片段变为可实时运行的交互沙箱。" /:::
    :::
:::
