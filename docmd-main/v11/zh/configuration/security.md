---
title: "安全与 HTML 策略"
description: "在 docmd 中配置 HTML 净化策略、严格链接校验、允许的 iframe 域名以及按需暴露的环境变量白名单。"
type: reference
---

`docmd` 实施多层安全防护模型，保护编译后的文档站点免受跨站脚本（XSS）、不安全嵌入内容、密钥泄露及未经验证的第三方 URL 威胁。配合由 `lite-audit` 驱动的 `docmd doctor`，即可在每次部署前自动审计构建产物。

## 最小化配置

```json "docmd.config.json"
{
  "security": {
    "html": "allow",
    "strictLinkSanitizing": true,
    "allowedIframeHosts": [
      "youtube.com",
      "vimeo.com",
      "codesandbox.io",
      "stackblitz.com"
    ],
    "allowEnv": ["DOCS_VERSION", "SITE_STAGE"]
  }
}
```

## 选项参考

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `security.html` | `"allow" \| "escape" \| "strip"` | `"allow"` | 控制 Markdown 中原生 HTML 块的处理方式（旧版别名 `htmlPolicy`）。 |
| `security.strictLinkSanitizing` | `boolean` | `true` | 拦截 Markdown 链接与容器中的 `javascript:`、`vbscript:` 以及不安全的 `data:` URL。 |
| `security.allowedIframeHosts` | `string[]` | 内置嵌入主机列表 | 限制 `::: embed` 容器允许嵌入的 iframe 来源域名。 |
| `security.allowEnv` | `string[]` | `[]` | 显式允许在 Markdown 中通过 `{{ env.* }}` 读取的环境变量白名单。 |

## HTML 处理策略

| 模式 | 处理行为 | 适用场景 |
| :--- | :--- | :--- |
| `"allow"` *（默认）* | 将原生 HTML 元素直接渲染为 DOM 节点。 | 可信仓库，用于编写自定义组件或 `layout: blank` 页面。 |
| `"escape"` | 将原生 HTML 标签转义为安全实体（`&lt;div&gt;`）。 | 接受外部 Pull Request 的公开仓库。 |
| `"strip"` | 从编译输出中彻底移除原生 HTML 标签。 | 要求纯 Markdown 输出的严格安全环境。 |

::: callout warning "仅在可信仓库中使用 allow 模式" icon:alert-triangle
当 `security.html` 设为 `"allow"` 时，Markdown 文件内的 `<script>` 标签会在读者浏览器中执行。只要仓库接收来自非可信贡献者的内容提交，请务必改用 `"escape"` 或 `"strip"`。
:::

## 外部链接隔离与 iframe 沙箱

- **外部链接**：所有 `external:` 链接与外部容器动作均会自动附加 `target="_blank" rel="noopener noreferrer"`。
- **沙箱化嵌入**：`::: embed` 通过 `embed-lite` 渲染带沙箱限制的 `<iframe>` 组件，防止子页面访问父级 DOM 或劫持顶层导航。
- **环境变量白名单**：只有显式列在 `security.allowEnv` 中（或以 `DOCMD_VAR_` 为前缀）的环境变量才能插值到 Markdown 页面中，彻底避免 CI 运行器中的敏感密钥意外泄露。

## 相关内容

::: grids
    ::: grid
        ::: tile "Doctor 诊断与安全审计" url:"../reference/doctor.md" icon:"shield-check" description:"使用 docmd doctor 与 lite-audit 运行静态安全、CSP 和链接审计。" /:::
    :::
    ::: grid
        ::: tile "环境变量" url:"../variables/environment-variables.md" icon:"key-round" description:"通过 DOCMD_VAR_* 与 security.allowEnv 安全注入构建期 CI 变量。" /:::
    :::
:::
