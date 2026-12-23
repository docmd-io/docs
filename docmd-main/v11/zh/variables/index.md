---
title: "变量与运行时"
description: "在 docmd Markdown 文件中进行构建期站点、配置、Git 与环境变量插值，同时支持响应式的客户端用户个性化。"
---

在 `docmd` 中，使用 `{{ variable }}` 表达式即可将动态值插入 Markdown 正文、代码块、横幅和页脚。构建期变量会在编译阶段解析站点元数据、配置项、Git 提交和白名单环境变量；而 `{{ user.* }}` 动态变量则无需重新构建，直接在浏览器中实时水合更新。

![变量与运行时插值示意图](/assets/images/docs/variables-runtime.webp){.size-large .align-centre}

无需在几十个 Markdown 文件中硬编码公司名称、API 地址、版权年份或版本号，只需使用简洁的模板表达式统一引用即可：

```markdown
欢迎查阅 **\{{ site.title }}** v\{{ docmd.version }} 文档！
当前版权年份：© \{{ docmd.buildYear }}。
```

::: callout info "本次构建中的实时变量求值" icon:sparkles
以下数值由 `docmd` 编译器在本次文档构建时实时解析：
- **站点标题：** {{ site.title }}
- **编译器版本：** v{{ docmd.version }}
- **构建年份：** © {{ docmd.buildYear }}
- **当前 Git 分支：** {{ docmd.gitBranch || "main" }}
- **当前 Git 提交：** {{ docmd.gitCommit || "HEAD" }}
- **当前页面 Slug：** `{{ page.slug }}`
:::

## 模板语法

变量引擎采用双花括号表达式语法：

```markdown
\{{ variableName }}
```

### 回退默认值

当变量可能未被定义时（例如本地预览环境或可选配置项），使用 `||` 运算符指定回退默认值：

```markdown
连接到我们的服务器：`\{{ server.endpoint || "https://api.example.com" }}`。
欢迎回来，\{{ user.name || 'Guest' }}！
目标构建版本：\{{ targetVersion || 2.0 }}。
```

回退值支持以下类型：
* 单引号字符串：`'example'`
* 双引号字符串：`"example"`
* 数值：`42` 或 `2.0`
* 标识符：`default`

### 空白容错

表达式允许在变量名和回退运算符两侧添加任意空格：

```markdown
\{{   myVar   }}
\{{ env.PORT || "8080" }}
```

## Markdown 语法与 JavaScript API 映射关系

Markdown 模板中可用的每个变量都与客户端 JavaScript SDK（`window.docmd.var.get()`）一一对应：

| 变量类型 | Markdown 模板 | 客户端 JavaScript API | 命名空间规则 |
| :--- | :--- | :--- | :--- |
| **用户 / 项目变量** | `\{{ apiEndpoint }}` | `window.docmd.var.get("apiEndpoint")` | 在 `docmd.config.json` 或 frontmatter 中定义，不加 `docmd.` 前缀。 |
| **嵌套用户变量** | `\{{ cloud.apiEndpoint }}` | `window.docmd.var.get("cloud.apiEndpoint")` | 配置中的嵌套 JSON 对象，使用点号访问。 |
| **编译器版本** | `\{{ docmd.version }}` | `window.docmd.var.get("docmd.version")` | 保留的 `docmd.` 编译器元数据命名空间。 |
| **构建年份** | `\{{ docmd.buildYear }}` | `window.docmd.var.get("docmd.buildYear")` | 保留的 `docmd.` 命名空间。 |
| **Git 元数据** | `\{{ docmd.gitCommit }}` | `window.docmd.var.get("docmd.gitCommit")` | 保留的 `docmd.` 或 `git.` 命名空间。 |
| **站点元数据** | `\{{ site.title }}` | `window.docmd.var.get("site.title")` | 源自项目配置的保留 `site.` 命名空间。 |
| **动态用户会话** | `\{{ user.apiKey }}` | `window.docmd.var.get("user.apiKey")` | 以 `user.` 开头或在 `dynamic` 中声明，DOM 中实时响应。 |

::: callout info "命名空间规范：为什么不能写成 `{{ docmd.apiEndpoint }}`？" icon:shield-alert
* `docmd.` 命名空间（`docmd.version`、`docmd.buildYear`、`docmd.gitCommit` 等）**严格保留给 `docmd` 内部编译器元数据使用**。
* 用户自定义变量（来自 `docmd.config.json` 或页面 frontmatter）**绝对不要**添加 `docmd.` 前缀。如果你定义了 `"apiEndpoint": "https://api.example.com"`，在 Markdown 中直接写 `{{ apiEndpoint }}`，在 JavaScript 中通过 `window.docmd.var.get("apiEndpoint")` 获取。
:::

## 变量生命周期：构建期 vs. 运行时

`docmd` 将变量的生命周期清晰划分为两个阶段：

::: mermaid title:"变量解析管线" icon:workflow align:center zoom:true
graph TD
    subgraph Source["1. 输入与定义"]
        B1["docmd.config.json<br/><code>variables</code> 配置块"]
        B2["Git 与环境<br/><code>env.*</code>, <code>DOCMD_VAR_*</code>, Git 根目录"]
        B3["内置元数据<br/><code>version</code>, <code>buildYear</code>, <code>page.slug</code>"]
    end

    subgraph Compiler["2. 构建期静态解析"]
        Source --> VReg["VariableRegistry (@docmd/parser)"]
        VReg --> Interp["Markdown 与配置插值器"]
        Interp --> HTML["静态 HTML（零 JS 开销）"]
        Interp --> Markers["动态标记 &lt;span data-docmd-var&gt;"]
    end

    subgraph Runtime["3. 客户端响应式运行时"]
        Markers --> DRuntime["docmd-runtime.js (window.docmd)"]
        DRuntime --> DOM["实时水合与代码片段更新"]
        DRuntime --> Events["跨窗口 postMessage 与事件"]
    end
::: /mermaid

::: grids
    ::: grid
        ::: card "构建期静态变量" icon:cpu
        静态变量在 `docmd build` 期间直接编译为纯 HTML，零客户端 JavaScript 执行开销、零额外网络请求、零累计布局偏移（CLS）。
        :::
    :::
    ::: grid
        ::: card "客户端响应式变量" icon:sparkles
        动态会话变量（如 API 密钥和用户名）由 `docmd-runtime.js` 实时水合。通过 JavaScript 或用户输入更新后，页面中所有匹配占位都会即时同步刷新。
        :::
    :::
::: /grids

### 构建期静态变量

在 `docmd build` 阶段完成解析的变量会直接固化为静态 HTML，不会引入任何前端运行时开销或页面闪烁。

### 客户端响应式动态变量

被标记为动态或包含用户会话属性的变量（例如 `user.name` 或 `user.apiKey`）会被包裹在无侵入的 DOM 标记中：

```html
<span data-docmd-var="user.name" class="docmd-var">Guest</span>
```

在运行时，`docmd-runtime.js` 会自动填充这些值，并在页面正文、代码块以及 SPA 路由切换之间保持实时同步，无需刷新页面。

## 架构设计：引擎与界面分离

为了保证极致速度与稳定性，`docmd` 在界面表现层与无头动态运行时之间保持严格边界：

* **`docmd-runtime.js`**：无头动态引擎，默认打包到所有模板中（`default`、`summer` 等），负责变量注册表、事件订阅、客户端状态和跨窗口通信，绝不干涉 DOM 动画或样式。
* **`docmd-main.js`**：界面交互脚本，负责主题切换、移动端菜单、SPA 导航和界面交互。每次 SPA 页面切换完成后，都会调用 `window.docmd.sync()` 确保动态变量完整水合。

::: callout tip "全模板通用兼容" icon:check-circle
由于 `docmd-runtime.js` 内置于每一套模板，任何自定义主题或第三方布局插件都能开箱即用获得完整的变量与动态个性化能力。
:::

## 下一步

继续深入阅读各主题的完整指南：

::: grids
    ::: grid
        ::: card "内置变量" icon:terminal
        涵盖构建年份、日期、版本号和 Git 元数据的零配置系统变量。
        [阅读指南](./built-in-variables.md)
        :::
    :::
    ::: grid
        ::: card "配置与自定义变量" icon:settings
        在 `docmd.config.json` 中声明自定义变量，并复用于页脚、横幅与正文。
        [阅读指南](./config-variables.md)
        :::
    :::
::: /grids

::: grids
    ::: grid
        ::: card "环境变量" icon:server
        接入 CI/CD 环境变量以及 `DOCMD_VAR_*` 零前缀自动提升。
        [阅读指南](./environment-variables.md)
        :::
    :::
    ::: grid
        ::: card "客户端运行时与个性化" icon:sparkles
        使用客户端 SDK（`window.docmd`）打造实时会话与交互式个性化代码块。
        [阅读指南](./runtime-personalisation.md)
        :::
    :::
::: /grids
