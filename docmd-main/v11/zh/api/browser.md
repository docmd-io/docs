---
title: "浏览器与事件 API"
description: "客户端 API 参考：涵盖 docmd.compile()、实时 WebSocket RPC、通用弹窗 API、响应式变量以及 SPA 生命周期事件。"
type: reference
---

`docmd` 提供了四项浏览器端能力：同构的 **`docmd.compile()`** 编译引擎（`@docmd/live`）、**`window.docmd`** 客户端运行时与实时服务器 RPC 桥接、**通用 `<dialog>` 弹窗 API**，以及面向 SPA 安全自定义脚本的 **DOM 生命周期事件**。

## 同构浏览器编译

通过 CDN 或自托管静态文件加载浏览器端打包产物，即可在浏览器内将 Markdown 编译为完整的 HTML 文档：

```html
<link rel="stylesheet" href="https://unpkg.com/@docmd/ui/assets/css/docmd-main.css">
<script src="https://unpkg.com/@docmd/live/public/docmd-live.js"></script>
```

调用 `docmd.compile(markdown, config)`，并将返回的 HTML 字符串挂载到 `<iframe srcdoc>` 中以实现样式隔离：

```javascript
const html = await docmd.compile(editor.value, {
  title: 'Live Preview',
  theme: { appearance: 'light', palette: 'indigo' }
});
previewFrame.srcdoc = html;
```

## 实时服务器 RPC 与热重载状态

在 `docmd dev` 运行期间（或在开启 `serve.actions.enabled: true` 的 `docmd serve` 模式下），`window.docmd` 会为交互式插件提供 WebSocket RPC 辅助方法：

- **`docmd.call(action, payload)`**：调用服务端 action 处理函数，并返回包含响应结果的 `Promise`。
- **`docmd.send(name, data)`**：向服务端发送无需等待响应的事件（fire-and-forget）。
- **`docmd.on(name, callback)`**：订阅服务端推送的事件，并返回一个取消订阅函数。
- **`docmd.isLive()` / `docmd.ping(timeoutMs)`**：检查当前实时服务器的连接状态。
- **`docmd.scheduleReload(key, data)` / `docmd.afterReload(key, cb)`**：在热重载前后保留临时 UI 状态。

```javascript
const threads = await window.docmd.call('threads:get-threads', { file: 'docs/index.md' });
const unsubscribe = window.docmd.on('threads:updated', (data) => renderThreads(data));
```

## 通用弹窗 API

所有官方模板均内置基于原生 HTML `<dialog>` 的顶层无障碍弹窗（`window.docmd.modal`）：

- **`window.docmd.modal.open({ content, icon?, title?, type? })`**：打开一个包含 DOM 节点或 HTML 字符串的弹窗（`type` 可选值为 `'table' | 'image' | 'generic'`）。
- **`window.docmd.modal.close()`**：关闭当前弹窗，并将焦点恢复至触发元素。
- **`window.docmd.modal.isOpen()`**：弹窗打开时返回 `true`。

```javascript
const panel = document.createElement('div');
panel.textContent = 'Custom inspector content';

window.docmd.modal.open({
  content: panel,
  icon: 'code',
  title: 'Inspector',
  type: 'generic'
});
```

## 客户端 DOM 生命周期事件

由于 `docmd` 通过 SPA 路由切换页面内容而不触发整页刷新，自定义脚本应当监听 `document` 生命周期事件，而不是仅依赖 `DOMContentLoaded`：

| 事件 | Detail 负载 | 触发时机 |
| :--- | :--- | :--- |
| `docmd:page-mounted` | `{ url }` | SPA 导航将新页面挂载到 DOM 后立即触发。 |
| `docmd:var-changed` | `{ key, value }` | 通过 `window.docmd.var.set()` 更新响应式客户端变量时触发。 |
| `docmd:cookie-consent` | `{ accepted }` | 读者接受或拒绝 Cookie 同意弹窗时触发。 |
| `docmd:i18n-applied` | `{ locale, strings }` | 字符串模式的 `data-i18n` 翻译在空白页面上应用完成时触发。 |

```javascript
document.addEventListener('docmd:page-mounted', (event) => {
  initCustomWidgets(event.detail.url);
});
```

请确保事件监听器具备幂等性，避免在多次 SPA 路由切换后重复绑定处理函数。

## 相关内容

::: grids
    ::: grid
        ::: tile "客户端运行时变量" url:"../variables/runtime-personalisation.md" icon:"braces" description:"使用 window.docmd.var.get() 和 set() 实现响应式个性化。" /:::
    :::
    ::: grid
        ::: tile "实时编辑器" url:"../reference/live-api.md" icon:"play" description:"启动或导出独立的 @docmd/live 浏览器端编辑工作室。" /:::
    :::
:::
