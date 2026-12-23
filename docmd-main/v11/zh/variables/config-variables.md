---
title: "配置与自定义变量"
description: "了解如何在 docmd.config.json 中定义自定义变量、加载外部变量文件，并在配置字符串和文档内容中进行变量插值。"
---

你可以直接在 `docmd.config.json` 中定义自定义变量，或从外部 JSON 文件与 JavaScript 模块加载变量，并在整套文档中复用。

## 在配置中定义变量

在 `docmd.config.json` 中添加 `variables` 配置块：

```json
{
  "title": "Acme Cloud Docs",
  "variables": {
    "companyName": "Acme Technologies",
    "supportEmail": "support@acme.com",
    "cloud": {
      "apiEndpoint": "https://api.acme.cloud/v2",
      "region": "eu-west-1",
      "maxInstances": 50
    }
  }
}
```

### 在 Markdown 中访问

嵌套对象可以通过标准点号语法访问：

````markdown
如需联系运维团队，请发送邮件至 [\{{ supportEmail }}](mailto:\{{ supportEmail }})。

所有请求请发送至生产端点：
```bash
curl -X GET \{{ cloud.apiEndpoint }}/status \
  -H "X-Region: \{{ cloud.region }}"
```
````

构建完成后将直接解析为：

```bash
curl -X GET https://api.acme.cloud/v2/status \
  -H "X-Region: eu-west-1"
```

### 在客户端 JavaScript 与演练场中读取配置变量

`docmd.config.json` 中声明的所有用户变量都会自动序列化到客户端运行时（`window.__DOCMD_VARIABLES__`），可在浏览器脚本、自定义工具和交互式演练场中通过 `window.docmd.var.get()` 读取：

```javascript
// 读取 docmd.config.json 中定义的变量
const endpoint = window.docmd?.var?.get("cloud.apiEndpoint");
const region = window.docmd?.var?.get("cloud.region");
console.log(`Connecting to ${endpoint} in ${region}`);
```

::: callout tip "1:1 名称映射" icon:check-circle
变量键名与 Markdown 中的写法完全一致。如果在 Markdown 中使用 `{{ cloud.apiEndpoint }}`，在 JavaScript 中就应调用 `window.docmd.var.get("cloud.apiEndpoint")`。切勿为用户变量添加 `docmd.` 前缀。
:::

## 在配置字段中使用变量

`docmd` 在渲染站点布局、页脚元素和横幅**之前**会先执行一次统一的变量注册阶段。

这意味着你可以直接在配置字段中引用内置变量（例如 `\{{ docmd.buildYear }}` 或 `\{{ docmd.version }}`）以及你的自定义变量：

```json
{
  "title": "Acme Docs",
  "variables": {
    "companyName": "Acme Cloud Systems"
  },
  "footer": {
    "copyright": "Copyright © \{{ docmd.buildYear }} \{{ companyName }}. All rights reserved."
  },
  "layout": {
    "banners": {
      "top": {
        "content": "**docmd v\{{ docmd.version }} is live!** - Running \{{ title }} in region \{{ env.DEPLOY_REGION || 'global' }}."
      }
    }
  }
}
```

::: callout tip "统一解析周期" icon:refresh-cw
1. **变量注册**：`docmd build` 启动时，`VariableRegistry` 会注册所有内置变量（`docmd.buildYear`、`docmd.version` 等）、环境变量以及配置中的自定义 `variables`。
2. **配置插值**：`docmd` 递归遍历 `docmd.config.json`（如 `footer.copyright`、`layout.banners`、`title`），替换其中的 `{{ variable }}` 表达式。
3. **Markdown 渲染**：Markdown 处理器复用同一份注册表来渲染页面内容。
4. **一致结果**：站点页脚与 Markdown 正文始终展示完全一致的解析值，无需重复维护。
:::

## 外部变量文件

对于大型项目或团队共享数据，可以将 `"variables"` 指向外部 JSON 文件或 JavaScript 模块：

::: tabs
::: tab "外部 JSON 文件" icon:file-json
将 `variables` 指向项目中的 JSON 文件：

```json
{
  "variables": "./data/variables.json"
}
```

`./data/variables.json` 示例内容：

```json
{
  "auth": {
    "oauthUrl": "https://auth.acme.com/oauth2/token",
    "clientId": "acme-portal-production"
  },
  "limits": {
    "rateLimitPerMin": 1200
  }
}
```
::: /tab

::: tab "动态 JavaScript 模块" icon:file-code
将 `variables` 指向 JavaScript 文件以动态计算变量值：

```json
{
  "variables": "./data/variables.js"
}
```

`./data/variables.js` 导出一个对象或函数：

```javascript
module.exports = {
  dynamicTimestamp: new Date().toLocaleDateString('en-GB'),
  sdkVersion: require('./package.json').version,
  activeServices: ['auth', 'billing', 'analytics']
};
```
::: /tab
::: /tabs

::: card "最佳实践：单一数据源" icon:check-circle
借助外部 JavaScript 模块，你可以直接从 `package.json` 读取版本号或读取内部构建产物信息，确保文档与软件版本始终保持同步。
:::
