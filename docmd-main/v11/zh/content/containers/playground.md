---
title: "演练场"
description: "使用 ::: playground 容器嵌入可运行的 JavaScript 环境、实时 HTML 组件预览、Live/Code 标签页切换以及关联仓库源码的交互式脚本。"
---

`::: playground` 容器可将静态代码示例转化为独立可交互的运行沙箱。读者可以直接在页面上编辑代码，通过点击按钮或快捷键一键运行，查看结构化的控制台输出，在实时运行效果与底层源码之间切换，并实时预览 HTML/CSS 组件。

::: callout info "零配置轻量架构" icon:zap
演练场运行时完全基于原生 JavaScript 和 CSS 实现，不依赖任何重型前端框架。未使用演练场的页面不会加载任何额外字节。
:::

## 容器语法

````markdown
# 标准块级容器
::: playground [title:"工具栏标题"] [icon:icon_name] [live] [view:"code"|"live"] [tab:"preview"|"console"]
// JavaScript 或 HTML/CSS 代码片段
::: /playground # 显式容器闭合标记

# 自闭合外部脚本引用
::: playground src="./path/to/script.js" [title:"工具栏标题"] [icon:icon_name] [live] /:::

# 围栏代码块简写
```js playground [title:"工具栏标题"] [icon:icon_name] [live]
// JavaScript 代码片段
```
````

## 功能与支持的属性

| 参数 / 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **标题** | `"String"` \| `title:"..."` | 自动推断或 `"Playground"` | 工具栏标题文字（第 1 个位置参数或 `title:"..."`）。 |
| **源文件** | `src:PATH` \| `file:PATH` | 无 | 外部脚本文件的相对路径，构建时将内联至演练场编辑器。 |
| **图标** | `icon:NAME` | `"play"` | 可选。显示在标题旁的 [Lucide](external:https://lucide.dev/icons) 图标名称（如 `icon:code`、`icon:cpu`、`icon:layout`）。 |
| **语言** | `lang:LANG` | 自动推断（`"js"`） | 显式指定语言（`js`、`html`、`css`），默认根据文件扩展名或内部代码围栏推断。 |
| **自动执行** | `live` | `false` | 添加该属性后，页面加载时会自动执行代码。 |
| **初始视图** | `view:"code"` \| `view:"live"` | `"live"` | 初始激活的视图模式（`"live"` 显示输出/预览，`"code"` 直接打开代码编辑器）。 |
| **输出子标签页** | `tab:"preview"` \| `tab:"console"` | `"console"` 或 `"preview"` | 指定默认显示的输出子标签页（`"preview"` 或 `"console"`），也支持直接使用 `preview` 标记。 |
| **无代码模式** | `nocode` | `false` | 添加该属性（或 `code:false`）会隐藏顶部的 "Code" 切换按钮，仅展示实时预览。 |
| **只读模式** | `readonly` | `false` | 锁定编辑器禁止修改代码，但仍允许读者运行代码。 |
| **布局** | `layout:"stacked"` \| `"split"` | `"stacked"` | 设置面板布局：默认为带 Play/Code 切换的统一单面板，`"split"` 为左右分栏布局。 |
| **闭合标记** | `::: /playground`, `/:::`, `:::` | 标准闭合 | 支持显式闭合标记 `::: /playground`、自闭合 `/:::` 或通用 `:::`。 |

::: callout warning "安全提示与脚本执行" icon:shield-alert
演练场中的所有代码均完全在读者浏览器的客户端会话中运行。HTML 预览运行在具有不透明源（`null`）的沙箱 iframe 中，无法访问父页面 DOM 或 Cookie。启用 `live` 自动执行时，请确保代码片段来自可信的文档来源。
:::

## 使用示例

### 交互式 JavaScript 运行器

标准块级演练场，演示 `console.log`、`console.info`、`console.warn` 以及表达式返回值：

````markdown
::: playground title="JavaScript 控制台与返回值演示" icon:code live
```js
console.log("Hello from docmd!");
console.info("Status payload:", { status: "active", version: "0.9.9" });
console.warn("Notice: demo warning");
return "Execution completed successfully";
```
::: /playground
````

::: playground title="JavaScript 控制台与返回值演示" icon:code
```js
console.log("Hello from docmd!");
console.info("Status payload:", { status: "active", version: "0.9.9" });
console.warn("Notice: demo warning");
return "Execution completed successfully";
```
::: /playground

### 实时 HTML 组件预览

当演练场语言设置为 `html`（或 `lang:html`）时，演练场会自动选中 **Preview** 面板，并在沙箱框架中渲染 HTML/CSS：

````markdown
::: playground title="交互式组件预览" icon:layout live
```html
<div style="padding: 18px; border-radius: 10px; background: #0f172a; color: #38bdf8; font-family: system-ui, sans-serif; border: 1px solid #1e293b;">
  <div style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
    <span style="display:inline-block; width:10px; height:10px; border-radius:50%; background:#10b981;"></span>
    <strong style="color:#f8fafc; font-size:14px;">Instant Component Preview</strong>
  </div>
  <p style="margin:0 0 12px 0; font-size:13px; color:#94a3b8; line-height:1.5;">
    使用工具栏开关在 <strong>Play</strong> 实时渲染与 <strong>Code</strong> 源码视图之间自由切换。
  </p>
  <button style="padding:6px 14px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-size:12px; font-weight:600; cursor:pointer;" onclick="console.log('Action triggered from component preview!')">
    触发控制台日志
  </button>
</div>
```
::: /playground
````

::: playground title="交互式组件预览" icon:layout live
```html
<div style="padding: 18px; border-radius: 10px; background: #0f172a; color: #38bdf8; font-family: system-ui, sans-serif; border: 1px solid #1e293b;">
  <div style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
    <span style="display:inline-block; width:10px; height:10px; border-radius:50%; background:#10b981;"></span>
    <strong style="color:#f8fafc; font-size:14px;">Instant Component Preview</strong>
  </div>
  <p style="margin:0 0 12px 0; font-size:13px; color:#94a3b8; line-height:1.5;">
    使用工具栏开关在 <strong>Play</strong> 实时渲染与 <strong>Code</strong> 源码视图之间自由切换。
  </p>
  <button style="padding:6px 14px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-size:12px; font-weight:600; cursor:pointer;" onclick="console.log('Action triggered from component preview!')">
    触发控制台日志
  </button>
</div>
```
::: /playground

### 响应式变量与 docmd 运行时集成

演练场可以直接访问全局 `window.docmd` 运行时对象以及响应式变量：

````markdown
::: playground title="响应式变量浏览器" icon:sparkles live
```js
const buildYear = docmd.var.get("docmd.buildYear");
const siteTitle = docmd.var.get("site.title");

console.log("Site Title:", siteTitle);
console.log("Build Year:", buildYear);

// 修改客户端响应式变量
docmd.var.set("user.plan", "Enterprise");
console.info("Updated user plan to:", docmd.var.get("user.plan"));
return `Current Year: ${buildYear}`;
```
::: /playground
````

::: playground title="响应式变量浏览器" icon:sparkles
```js
const buildYear = docmd.var.get("docmd.buildYear");
const siteTitle = docmd.var.get("site.title");

console.log("Site Title:", siteTitle);
console.log("Build Year:", buildYear);

// 修改客户端响应式变量
docmd.var.set("user.plan", "Enterprise");
console.info("Updated user plan to:", docmd.var.get("user.plan"));
return `Current Year: ${buildYear}`;
```
::: /playground

### 代码优先的初始视图

配置演练场在页面加载时直接打开代码编辑器，同时保留触手可及的 "Play" 运行切换按钮：

````markdown
::: playground view:"code" title="阶乘算法（代码优先）" icon:code live
```js
// 递归计算阶乘
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const num = 5;
const result = factorial(num);
console.log(`Factorial of ${num} is:`, result);
return result;
```
::: /playground
````

::: playground view:"code" title="阶乘算法（代码优先）" icon:code
```js
// 递归计算阶乘
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const num = 5;
const result = factorial(num);
console.log(`Factorial of ${num} is:`, result);
return result;
```
::: /playground

### 引用仓库中的真实脚本

使用 `src` 属性直接关联仓库中的活跃脚本文件：

````markdown
::: playground src="./snippets/counter.js" title="实时外部脚本" icon:cpu live /:::
````

::: playground src="./snippets/counter.js" title="实时外部脚本" icon:cpu /:::

::: callout tip "代码持续同步" icon:refresh-cw
使用 `src="./path/to/file"` 时，`docmd` 会在构建阶段相对于当前文档页面或工作区根目录解析该文件。当代码库更新时，文档示例会在下次构建时自动同步，无需手动维护。如果源文件丢失或被移动，`docmd` 会优雅地显示提示横幅而不会中断构建。
:::

### 围栏代码块简写

对于无需容器块嵌套的快捷示例，可以直接在任意标准 Markdown 代码围栏后追加 `playground`：

````markdown
```js playground title="快速斐波那契运行器" icon:zap
function fib(n) {
  return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

console.log("Fib(10) =", fib(10));
return fib(10);
```
````

```js playground title="快速斐波那契运行器" icon:zap
function fib(n) {
  return n <= 1 ? n : fib(n - 1) + fib(n - 2);
}

console.log("Fib(10) =", fib(10));
return fib(10);
```

## 快捷键

演练场编辑器内置了常用的 IDE 快捷键，方便快速调试迭代：

| 快捷键 | 说明 |
| :--- | :--- |
| <kbd class="docmd-kbd">Cmd</kbd> + <kbd class="docmd-kbd">Enter</kbd> / <kbd class="docmd-kbd">Ctrl</kbd> + <kbd class="docmd-kbd">Enter</kbd> | 运行当前代码块。 |
| <kbd class="docmd-kbd">Tab</kbd> | 插入 2 个空格的缩进，而非切换浏览器焦点。 |
| <kbd class="docmd-kbd">Shift</kbd> + <kbd class="docmd-kbd">Tab</kbd> | 取消当前行或选中内容的缩进。 |

## 相关文档

如需深入了解 AST 解析钩子、构建期脚本解析、优雅的错误处理机制以及全局插件配置选项，请参阅 **[演练场插件架构与技术参考](../../plugins/playground.md)**。
