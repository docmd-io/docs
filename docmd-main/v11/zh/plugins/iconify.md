---
title: "Iconify 插件"
description: "在构建时内联来自 Iconify 的 200,000+ 开源矢量图标，支持本地磁盘缓存且零客户端 JavaScript。"
type: plugin
---

::: tag "可选" color:"info" /::: `@docmd/plugin-iconify` 在 `docmd` 内置 Lucide 图标的基础上，扩展支持 100+ 开源图标集中的 200,000+ 图标（Material Design Icons、Carbon、Tabler、Solar、Phosphor、Simple Icons 等）。图标仅在构建时拉取一次，缓存在 `.docmd/cache/icons/` 中，并以清晰的 SVG 内联输出，无需任何运行时 JS。

## 快速配置

通过 CLI 安装（或在 `docmd.config.json` 中声明 `"iconify": {}`，构建时将自动安装）：

```bash
npx @docmd/core add iconify
```

```json "docmd.config.json"
{
  "plugins": {
    "iconify": {
      "enabled": true
    }
  }
}
```

## 选项参考

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | 启用按需解析和缓存 Iconify SVG 图标。 |

## 图标语法

在导航条目、横幅、容器或行内 `::: icon` 容器中，为任意图标名称添加 `iconify:<collection>:<icon>`（或 `iconify:<collection>-<icon>`）前缀即可：

```markdown
::: icon iconify:mdi:rocket-launch color:primary /:::
::: callout tip "已验证" icon:"iconify:solar:shield-check-bold"
端到端构建校验已开启。
:::
::: button "GitHub" url:"external:https://github.com/docmd-io/docmd" icon:"iconify:carbon:logo-github" /:::
```

不带 `iconify:` 前缀的标准图标名仍会按原样解析为内置 Lucide 图标。

## 常用图标集

- **界面与通用**：`lucide`、`tabler`、`ph`（Phosphor）、`heroicons`、`solar`、`mdi`（Material Design）
- **开发与品牌**：`simple-icons`、`logos`、`carbon`、`octicon`、`devicon`

你可以在 [icon-sets.iconify.design](https://icon-sets.iconify.design/) 检索所有可用的图标名称。

## 缓存与诊断

下载后的 SVG 会存储在 `.docmd/cache/icons/` 中，后续重复构建可完全离线运行。如果冷构建时网络拉取失败，系统会使用安全的占位 SVG 防止布局错乱。运行 `docmd doctor` 可检查图标缓存的健康状态。

## 相关内容

::: grids
    ::: grid
        ::: tile "图标总览" url:"../theming/icons.md" icon:"shapes" description:"对比内置 Lucide 图标、行内图标与 Iconify 图标。" /:::
    :::
    ::: grid
        ::: tile "图标容器" url:"../content/containers/icons.md" icon:"sparkles" description:"嵌入支持自定义尺寸、颜色和链接的行内及块级图标。" /:::
    :::
:::
