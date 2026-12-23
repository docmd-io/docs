---
title: "客户端运行时与个性化"
description: "使用客户端 docmd-runtime.js SDK 和 window.docmd 驱动实时用户会话、交互式代码块与免刷新动态个性化。"
---

`docmd` 内置了一套轻量级、无头化的客户端运行时脚本 `docmd-runtime.js`，会自动打包进所有布局模板（包括默认模板以及 `summer` 等其他主题）。

该运行时暴露了 `window.docmd` 浏览器 API，让你可以根据用户登录态、当前选中的环境或表单输入，在不刷新页面的情况下实时更新文档中的变量内容。

## 将变量声明为动态变量

在 `docmd.config.json` 中声明哪些变量键属于动态变量：

```json
{
  "variables": {
    "dynamic": [
      "user.name",
      "user.apiKey",
      "selectedProject",
      "activeRegion"
    ]
  }
}
```

在 `docmd` 编译页面时，所有标记为动态（或以 `user.` 为前缀）的变量都会被包裹为响应式标记：

```html
<span data-docmd-var="user.apiKey" class="docmd-var">pk_test_sample</span>
```

## 浏览器 JavaScript API

客户端运行时提供了一套简洁直观的 API：

::: grids
    ::: grid
        ::: card "设置变量" icon:sliders
        `window.docmd.var.set(key, val)`
        实时更新整个 DOM、文本节点以及代码块中的对应变量值。
        :::
    :::
    ::: grid
        ::: card "获取变量" icon:search
        `window.docmd.var.get(key)`
        获取任意已注册运行时变量的当前生效值。
        :::
    :::
::: /grids

::: grids
    ::: grid
        ::: card "列出全部变量" icon:list
        `window.docmd.var.list()`
        返回包含所有已注册动态变量及其当前值的对象。
        :::
    :::
    ::: grid
        ::: card "同步 DOM" icon:refresh-cw
        `window.docmd.var.sync()`
        重新扫描并水合新注入的 HTML 或动态加载的组件。
        :::
    :::
::: /grids

### 代码示例：更新变量

```javascript
// 设置单个变量
window.docmd.var.set('user.apiKey', 'sk_live_99882244');

// 批量设置多个变量
window.docmd.var.set({
  'user.name': 'Sarah Connor',
  'activeRegion': 'eu-central-1'
});
```

页面上所有的 `<span data-docmd-var="...">` 元素与代码块占位都会立即更新。

## 交互式代码片段示例

运行时个性化最实用的场景之一，就是让读者能够直接使用自己的真实密钥复制并测试 API 命令：

````markdown
### API 鉴权请求

在终端中运行以下命令：

```bash
curl -X GET https://api.acme.com/v1/profile \
  -H "Authorization: Bearer \{{ user.apiKey || 'YOUR_API_KEY' }}"
```
````

### 实时交互变量演示

在下方演练场中修改浏览器运行时的 `user.apiKey`。运行代码或更改密钥后，`docmd-runtime` 会立即更新本页中的所有对应变量引用：

::: playground title="交互式变量测试器" icon:braces live
```js
// 在浏览器运行时动态修改响应式变量 user.apiKey
const demoKey = "sk_live_" + Math.random().toString(36).substring(2, 10);
docmd.var.set("user.apiKey", demoKey);

console.log("Updated user.apiKey to:", docmd.var.get("user.apiKey"));
return `Active API Key: ${demoKey}`;
```
:::

下方代码块会随着变量更新实时重新渲染：

```bash
curl -X GET https://api.acme.com/v1/profile \
  -H "Authorization: Bearer {{ user.apiKey || 'YOUR_API_KEY' }}"
```

::: callout tip "免疫 DOM XSS 攻击" icon:shield-check
`docmd-runtime.js` 引擎严格通过 `.textContent` 更新响应式 DOM 元素，绝不会将变量值作为原始 HTML 或脚本执行，即便变量值来源于用户输入也能彻底防范 DOM 型注入攻击。
:::

## 前端框架集成

::: tabs
::: tab "原生 JavaScript" icon:code
```javascript
// 监听用户登录事件并更新文档变量
function onUserLogin(session) {
  window.docmd.var.set({
    'user.name': session.fullName,
    'user.apiKey': session.activeToken,
    'user.orgId': session.organisationId
  });
}
```
::: /tab

::: tab "React / Next.js" icon:atom
```tsx
import { useEffect } from 'react';

export function DocsPersonaliser({ user }: { user: any }) {
  useEffect(() => {
    if (typeof window !== 'undefined' && (window as any).docmd) {
      (window as any).docmd.var.set({
        'user.name': user.name,
        'user.apiKey': user.apiKey
      });
    }
  }, [user]);

  return null;
}
```
::: /tab

::: tab "Vue / Nuxt" icon:feather
```vue
<script setup>
import { watchEffect } from 'vue';

const props = defineProps(['currentUser']);

watchEffect(() => {
  if (typeof window !== 'undefined' && window.docmd) {
    window.docmd.var.set({
      'user.name': props.currentUser?.name,
      'user.apiKey': props.currentUser?.token
    });
  }
});
</script>
```
::: /tab
::: /tabs

## 监听变量变更事件

你可以订阅运行时事件总线发出的变量更新事件：

```javascript
window.addEventListener('docmd:variable-change', (event) => {
  const { key, value } = event.detail;
  console.log(`Variable ${key} changed to:`, value);
});
```

## 跨窗口同步（iFrame 与门户集成）

如果你的文档站点被嵌入在主应用的 iframe 中，父级门户页面可以通过 `postMessage` 向文档推送变量更新：

```javascript
// 在父级应用窗口中调用：
const docIframe = document.getElementById('docs-frame');
docIframe.contentWindow.postMessage({
  type: 'docmd:set-variables',
  variables: {
    'user.name': 'Alex',
    'user.apiKey': 'sk_live_449911'
  }
}, '*');
```

`docmd-runtime.js` 监听器接收到消息后会自动更新页面中的所有变量。

::: callout tip "通用无头架构" icon:cpu
`docmd-runtime.js` 没有任何 UI 依赖，完全基于数据标记（`data-docmd-var`）运行，因此可以安全地与复杂的 SPA 路由、浅色/深色主题以及各类交互插件共存，不会引发 DOM 回归问题。
:::
