---
title: "URL 嵌入"
description: "通过内置的 embed-lite 解析器，简洁地嵌入 YouTube、Vimeo、Figma、CodePen、Gists 以及社交媒体内容。"
type: container
---

`embed` 容器由 [`embed-lite`](/embed-lite/) 驱动，可将受支持的外部 URL 自动转换为响应式、零延迟的嵌入内容。对于无法识别的 URL，它会自动降级为样式美观的链接按钮，而不会导致构建失败。

## 实时预览

::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::

## 语法

`embed` 是采用规范 `/:::` 写法的单行自闭合容器：

```markdown
::: embed "https://www.youtube.com/watch?v=0CSyIBHQy9g" /:::
::: embed url:"https://www.figma.com/file/..." /:::
```

## 选项与属性

| 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| 位置参数 URL / `url:"..."` | `string` | 媒体资源的绝对 URL（也接受 `link:"..."`）。 |
| 支持的平台 | 内置 | 通过 `embed-lite` 自动识别 YouTube、Vimeo、TikTok、X、Figma、GitHub Gists、CodePen、Spotify 等平台。 |
| 降级行为 | 自动 | 未识别的 URL 会安全地渲染为格式化链接按钮。 |

## 示例

### 降级链接按钮

```markdown
::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::
```

::: embed url:"https://docs.docmd.io/content/containers/embed/" /:::

## 相关文档

::: grids
    ::: grid
        ::: tile "embed-lite 工具库" url:"/embed-lite/" icon:"package" description:"查看完整的受支持平台列表与自定义嵌入器 API。" /:::
    :::
    ::: grid
        ::: tile "安全与 Iframe 沙箱" url:"../../configuration/security.md" icon:"shield" description:"使用 security.allowedIframeHosts 限制允许嵌入的 iframe 域名。" /:::
    :::
:::
