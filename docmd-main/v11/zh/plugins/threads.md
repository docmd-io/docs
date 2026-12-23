---
title: "讨论串插件（Threads）"
description: "直接存储在 Markdown 文件中的行内评论与评审讨论串。支持 docmd dev 和 docmd serve，并提供可选的 Git 同步。"
---

`@docmd/plugin-threads` 插件允许读者选中页面中的任意文本并发表评论。评论内容直接保存在对应页面的 Markdown 文件中（以 `::: threads` 区块存储），无需独立数据库，所有讨论记录都随文档一起保存在代码仓库里。

评论初始为仅自己可见的私密草稿，评论者可以像提交代码评审（Code Review）一样，将多条草稿一次性发布为一次**评审（Review）**。在 [`docmd serve`](../deployment/docmd-serve) 模式下，评论会绑定到反向代理传入的用户身份，强制执行权限控制，并支持将已发布的评审自动提交并推送到 Git 分支。

原作者：[@svallory](external:https://github.com/svallory)

::: callout info "Alpha 版本" icon:flask
该插件目前处于 Alpha 阶段。核心 API 与存储格式已趋于稳定，界面组件仍在持续迭代中。
:::

## 安装

```bash
npx @docmd/core add threads
```

在 `docmd.config.json` 中启用 `threads` 配置。不填写选项时将全部采用默认值：

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "sidebar": true,
      "autoPublish": {
        "seconds": 180,
        "startOn": true
      }
    }
  }
}
```

请参阅[选项参考](#options-reference)了解所有可配置项。

### 运行环境说明

讨论串功能依赖实时服务端：页面通过 WebSocket 与服务器通信以读取和写入评论。

* **`docmd dev`**：始终开启。任何访问开发服务器的人都可以发表评论，只需输入昵称，不做权限校验。
* **`docmd serve`**：在启用 [`serve.actions`](../deployment/docmd-serve#plugin-actions) 后生效。评论者身份由你的反向代理提供，并严格执行[权限控制](#under-docmd-serve-permissions)。
* **`docmd build`**：静态构建默认不包含评论交互界面，但已有的 `::: threads` 区块和 `==text=={t-...}` 高亮标记仍会正常解析。如需在静态构建中打包客户端资源，请在 `plugins.threads` 中设置 `"devOnly": false`。

## 交互效果预览

关联了讨论的文本会显示<span class="threads-preview-highlight">行内高亮底色</span>，对应的讨论卡片样式如下：

<div class="threads-preview-card">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;2天前</div>
    <div class="threads-preview-body">这一节可以加一张架构图来帮助理解，你觉得怎么样？</div>
  </div>
  <div class="threads-preview-comment threads-preview-reply">
    <div class="threads-preview-avatar">B</div>
    <div class="threads-preview-meta"><strong>Bob</strong>&nbsp;·&nbsp;1天前</div>
    <div class="threads-preview-body">好主意，我来补一张 Mermaid 流程图。这里支持 <code>sequenceDiagram</code> 吗？</div>
    <div class="threads-preview-reactions">
      <div class="threads-preview-reaction">+1 <span>2</span></div>
      <div class="threads-preview-reaction">想法 <span>1</span></div>
    </div>
  </div>
  <div class="threads-preview-comment threads-preview-reply">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;12小时前</div>
    <div class="threads-preview-body">很棒，先用一张简洁的流程图就很清晰了。</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ 新增评论</div>
  </div>
</div>

多条高亮会自动循环使用<span class="threads-preview-highlight-blue">不同的配色方案</span>以便区分：

<div class="threads-preview-card threads-preview-card-blue">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">C</div>
    <div class="threads-preview-meta"><strong>Charlie</strong>&nbsp;·&nbsp;3天前</div>
    <div class="threads-preview-body">这里需要补充说明向后兼容性吗？</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ 新增评论</div>
  </div>
</div>

已解决的讨论会以弱化状态展示：

<div class="threads-preview-card threads-preview-card-resolved">
  <div class="threads-preview-comment">
    <div class="threads-preview-avatar">A</div>
    <div class="threads-preview-meta"><strong>Alice</strong>&nbsp;·&nbsp;5天前&nbsp;&nbsp;<span class="threads-preview-resolved-badge">已解决</span></div>
    <div class="threads-preview-body">已修正配置示例中的拼写错误。</div>
  </div>
  <div class="threads-preview-footer">
    <div class="threads-preview-footer-btn">+ 新增评论</div>
  </div>
</div>

视口右侧边缘会停靠一个标签触发器 <span class="threads-preview-fab"><span class="threads-preview-fab-badge">2</span></span>，实时显示未解决的讨论数量。将鼠标悬停在任意高亮文本上即可在正文旁看到行内评论预览卡片，点击右侧标签则会展开讨论抽屉。讨论状态在抽屉开关之间平滑保持，无需刷新页面。

## 评论的存储方式

已发布的评论会直接写入所属页面的 Markdown 文件中。被高亮的文本会附带对应讨论 ID 的标记，讨论内容则存放在 `::: threads` 区块内：

```markdown
# Engine Overview

Core architecture features ==highlighted text=={t-a1b2c3d4} with an attached thread.

::: threads
  ::: thread t-a1b2c3d4
    ::: anchor
      highlighted text
    :::

    ::: comment c-e5f6a7b8 "Alice" "2026-04-09" by alice review r-1a2b3c4d
      This text requires additional technical detail.
    :::
    ::: comment c-d9e0f1a2 "Bob" "2026-04-10" reply-to c-e5f6a7b8 by bob review r-5e6f7a8b
      Updated with extra specifications.

      ::: reactions
        - 👍 Alice Smith {alice}, Bob {8812031}
      :::
    :::
  :::
:::
```

* `::: thread <id>` 表示一个讨论串。已解决的讨论串会写为 `::: thread <id> resolved "<name>" "<date>"`。
* `::: anchor` 保存原始引用文本，即使正文日后发生改动，仍能看清当时讨论的是哪段内容。
* `::: comment <id> "<name>" "<date>"` 表示单条评论，按需依次可附加 `reply-to <id>`、`edited "<date>"`、`by <author key>` 和 `review <review id>`。
* `by` 记录评论者的作者键（author key）：在 `docmd serve` 下即代理传入的身份标识。`review` 记录发布该评论的评审 ID。
* 单个页面允许存在多个 `::: threads` 区块，所有区块都会被读取。新讨论会追加到最后一个区块中；仅当页面尚无此类区块时，才会在文末新建一个。代码块围栏内的 `::: threads` 示例（例如上文）会被自动忽略。

旧版页面中缺少 `by`、`review` 或 `::: anchor` 的评论仍可正常兼容解析。

#### Markdown 中的表情回应

`::: reactions` 区块每行记录一种表情，每位回应者以显示名称加大括号中的身份键表示：

```markdown
::: reactions
- 👍 Alice Smith {alice}, Bob {8812031}
- 🎉 Alice Smith {alice}
:::
```

身份键用于区分同名用户，并在用户改名后依然保留其表情回应。名称或键中的 `\`、`,`、`{`、`}` 会使用反斜杠转义。前端界面仅展示用户名称。

仅包含名称的旧格式（`- 👍 Alice, Bob`）仍然可读。这类记录不含身份键，因此不会关联个人主页链接，也不会被批量改写。

评论正文中禁止出现独立的 `:::` 容器围栏行，以免破坏页面标记；此类内容会被服务端以 `threads/invalid` 拒绝。

## 草稿与评审

评论不会立即写入页面文件。每一次新建讨论、回复、编辑、删除、标记解决和添加表情，都会先记入评论者的私密**草稿日志**。草稿仅评论者本人可见并带有“草稿（Draft）”徽章，其他读者看到的仍是已发布的页面内容。

当评论者点击发布时，所有草稿会作为一次**评审（Review）**原子性地写入对应页面（要么全部写入成功，要么全部不写入）。如果某条草稿的目标已不存在（例如期间他人删除了该讨论串），系统会跳过该变更并发布其余内容。

### 自动发布与汇总模式

每位评论者在个人日志中都有独立的发布模式：

* **自动模式（Auto）**：草稿会在最后一次操作后的 `autoPublish.seconds`（默认 180 秒）后自动发布。评审区会显示倒计时，且刷新页面后依然保留。
* **汇总模式（Collect）**：草稿保持暂存，直到评论者手动点击**发布（Publish）**。

通过播放/暂停按钮可在两种模式间切换。`autoPublish.startOn` 决定新评论者的默认模式（`true` 表示自动模式）。将 `autoPublish` 设为 `false` 可让全站仅采用手动汇总模式：界面不显示播放/暂停按钮，也不会自动发布。

### 评审标题与摘要

当评论者存在未发布的评论时，评审区会显示**评审标题（Review title）**和**摘要（Summary）**输入框。保存它们会重置自动发布倒计时。

* 标题为单行文本，最多 120 个字符。未填写时会自动生成默认标题，例如 `Comments by Alice: 3 comments on Engine Overview, +1 page`。
* 摘要为可选项，保留换行符，最长截断至 2000 个字符。
* 开启 [Git 同步](#git-sync) 后，标题会作为 Git 提交主题，摘要会作为提交正文。

下一次评审开始时，标题和摘要会自动清空。

### 丢弃评审

* **未发布的评审**：点击**丢弃（Discard）**并确认后，将清空所有未发布的草稿，不会改动任何页面文件。
* **已发布的评审**：其作者或管理员可在“评审（Reviews）”选项卡中将其丢弃。该评审发起的讨论串及其回复和高亮会被移除，其添加的回复也会被删除，所做的编辑、删除、解决和表情回应均会被回滚。该评审仍会保留在列表中并标记为“已丢弃（Discarded）”。

在 `docmd dev` 模式下，任何人都可以丢弃任意评审。

### 编辑、表情回应与删除

* **编辑（Edit）**：可编辑自己的评论。在评审中，编辑本身也是一条草稿，发布前显示为待生效变更，发布后会标注“已编辑（edited）”。在 `docmd serve` 下，管理员也可编辑任何人的评论。
* **删除（Delete）**：可删除自己的评论和草稿，管理员可删除任意评论。详见[权限控制](#under-docmd-serve-permissions)。
* **表情回应（Reactions）**：每条评论下方均支持表情回应。点击表情即可添加，再次点击即可撤回；鼠标悬停可查看回应者名单。表情回应同样作为草稿随下一次评审一并发布。

### 表情回应配置

通过 `plugins.threads.reactions` 配置可用的表情回应：

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "reactions": {
        "emoji": ["👍", "👎", "😄", "🎉", "😕", "❤️", "🚀", "👀"],
        "restricted": false
      }
    }
  }
}
```

以上均为默认值。

* `emoji` 为每条评论下方显示的快捷表情列表，可配置 1 至 20 个不重复的单个 Emoji（带肤色、国旗和复合 Emoji 均计为 1 个）。
* 当 `restricted: false` 时，表情栏末尾会显示 **+** 按钮以打开完整表情选择器，允许使用任意 Emoji。选择器及其数据随站点本地提供，不依赖外部 CDN，且在首次点击时按需加载。
* 当 `restricted: true` 时，仅允许使用 `emoji` 列表中的表情，不显示 **+** 按钮，服务端会以 `threads/reaction-not-allowed` 拒绝其他表情。即便某表情已从列表中移除，已添加的该表情依然可以正常撤回。

例如，仅允许使用三个表情：

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "reactions": { "emoji": ["👍", "❤️", "🎉"], "restricted": true }
    }
  }
}
```

### 个人主页链接

设置 `plugins.threads.profileUrl` 可将评论作者、表情回应者和评审作者的姓名渲染为指向其个人主页的链接：

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "profileUrl": "https://github.com/{id}"
    }
  }
}
```

该值必须是包含 `{id}` 占位符的绝对 `http:` 或 `https:` URL。渲染时 `{id}` 会被替换为经 URL 编码的作者键。默认值为 `null`（不生成自动链接）。

仅在作者键来自可靠的身份提供方（例如受信任请求头代理传入的 GitHub 用户名）时启用此项。在 `docmd dev` 下，键由浏览器端自行输入，因此自动链接会指向任意输入的字符串。

* 链接在页面渲染时根据 `authors.json` 与 URL 模板动态生成，Markdown 源文件中不保存链接。
* “解决者（Resolved by）”仅显示姓名，不渲染链接。
* 所有链接自动附加 `rel="nofollow noopener ugc"`。
* 无 JavaScript 的静态页面也会保留构建时生成的相同链接。

### 个人主页链接偏好

每位用户可在身份面板中设置自己姓名的链接方式：

| 选项 | 效果 |
| :--- | :--- |
| 自动（Automatic） | 当站点配置了 `profileUrl` 时使用自动模板链接。 |
| 自定义链接（Custom link） | 填写自己的 `http:` 或 `https:` URL，最长 2048 个字符。 |
| 不使用链接（No link） | 姓名始终以纯文本展示，不带链接。 |

该偏好保存在 `.threads/authors.json` 的 `link` 字段中，并应用于用户姓名出现的全部位置。省略表示自动，字符串表示自定义链接，`false` 表示不使用链接。自定义链接由用户自行声明，系统不做归属验证。

```json ".threads/authors.json"
{
  "alice": { "name": "Alice", "link": "https://example.com/alice" },
  "bob": { "name": "Bob", "link": false }
}
```

## 主题定制与独立组件

### CSS 变量与样式定制

讨论串界面采用渲染在 Shadow DOM 中的 Web Components 构建，不会与站点自身 CSS 相互干扰。外观通过 `--threads-*` CSS 自定义属性控制，插件在浅色与深色模式下会自动映射 `docmd` 的模板与主题变量，开箱即与站点风格保持一致。

你可以在 `:root`、`body`、`threads-app` 或任意祖先元素上覆盖任意变量：

```css
:root {
  --threads-accent: #7c3aed;
  --threads-radius: 2px;
  --threads-panel-width: 420px;
}
```

可用变量分组如下：

| 分组 | 变量 |
| :--- | :--- |
| 表面背景 | `--threads-surface`、`-surface-raised`、`-surface-muted` |
| 文本颜色 | `--threads-fg`、`-fg-strong`、`-fg-muted` |
| 边框与焦点 | `--threads-border`、`-border-strong`、`-focus` |
| 强调色与状态 | `--threads-accent`、`-accent-strong`、`-accent-soft`、`-on-accent`、`-danger`、`-danger-soft`、`-draft` |
| 高亮底色 | `--threads-hl-<colour>` 与 `-hl-<colour>-strong`（支持 yellow、blue、green、pink、purple、orange 和 neutral） |
| 字体排版 | `--threads-font`、`-font-mono`、`-font-size`、`-font-size-sm`、`-line-height` |
| 形状与阴影 | `--threads-radius`、`-radius-lg`、`-shadow`、`-shadow-lg`、`-control-height`、`-control-height-sm` |
| 布局尺寸 | `--threads-panel-width`、`-z-panel`、`-z-fab` |

如需更精细的样式调整，各组件均暴露了 `::part()` 钩子：

```css
threads-comment::part(author) { font-weight: 700; }
threads-button::part(base) { text-transform: uppercase; }
```

各组件暴露的部件列表请参阅 [插件包 README](https://github.com/docmd-io/docmd/blob/main/packages/plugins/threads/README.md#theming)。

::: callout warning "旧版 CSS 变量的破坏性变更" icon:triangle-alert
原有的 `--tc-*` 变量已移除，且不再依赖或加载 Shoelace。如果你的站点此前覆盖了 `--tc-*` 变量或定制了 Shoelace 部件样式，请迁移至新的 `--threads-*` 变量体系。
:::

### 在其他项目中使用组件

构成讨论串界面的核心组件（`threads-button`、`threads-dialog`、`threads-editor`、`threads-reactions` 和 `threads-comment`）均为标准的自定义元素（Custom Elements），可在 `docmd` 之外的任意前端框架中复用：

```js
import '@docmd/plugin-threads/components';
import '@docmd/plugin-threads/threads.css'; // 可选：从站点主题映射样式变量
```

不引入样式表时，各组件会回退到内置浅色样式，你也可以自行定义 `--threads-*` 变量。每个标签仅在尚未注册时定义，因此在同一页面重复加载不会抛出异常。

* 数据通过属性（properties）传入：`comment`、`bodyHtml`、`reactions`、`viewer`、`options`。
* 用户操作通过 `threads-*` 自定义事件向外通知，例如 `threads-submit`、`threads-react`、`threads-reply`、`threads-edit` 和 `threads-delete`。
* `bodyHtml` 被视为受信任内容：`threads-comment` 会直接将其渲染为 HTML 而不做二次净化。如传入外部内容，请先自行消毒处理。

React 19 及以上版本可直接使用这些自定义元素。React 18 及更早版本会将所有数据作为字符串属性传递且无法直接监听自定义事件，因此需要使用 `@lit/react` 包装：

```jsx
import React from 'react';
import { createComponent } from '@lit/react';
import { ThreadsReactions } from '@docmd/plugin-threads/components';

export const Reactions = createComponent({
  tagName: 'threads-reactions',
  elementClass: ThreadsReactions,
  react: React,
  events: { onReact: 'threads-react' },
});
```

插件包本身不内置框架包装器。其他框架的接入方式请参阅 [插件包 README](https://github.com/docmd-io/docmd/blob/main/packages/plugins/threads/README.md#using-the-components-without-docmd)。最低浏览器版本要求为 Chrome/Edge 114、Safari 17 和 Firefox 125。

### 评审抽屉

在实时页面中，讨论抽屉包含两个选项卡：

* **Threads（讨论）**：列出当前页面的所有讨论串。若原高亮文本已从页面中删除，对应讨论会归入**孤立讨论（Orphaned）**分组并保留原始引用文本。抽屉还会提示你在全站范围内有多少条自己的讨论失去了锚点。
* **Reviews（评审）**：按时间倒序列出所有评审记录，展示标题、作者、日期、已发布或已丢弃徽章，以及指向各条评论的直达链接。对于你有权撤销的已发布评审，会显示**丢弃（Discard）**按钮。

抽屉底部的**评审区**汇总展示未发布评论数、**发布（Publish）**按钮、自动/汇总模式切换及倒计时、**丢弃（Discard）**按钮，以及标题和摘要输入框。即使抽屉处于收起状态，自动发布倒计时仍会持续运行并在到期时准时发布；此时右侧标签句柄会以徽标显示未发布评论数量。

访问 `<page>#thread-<id>` 链接会自动滚动到目标讨论并闪烁高亮提示。

## 在 `docmd serve` 下运行

### 身份认证

`docmd` 本身不内置登录系统。在 `docmd serve` 下，评论者身份由前置认证反向代理通过 [`serve.actions.identityHeader`](../deployment/docmd-serve#plugin-actions-identity-behind-a-reverse-proxy) 指定的请求头传入。页面不会弹窗要求输入姓名，前端提交的任何姓名或身份键都会被服务端忽略。

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  }
}
```

该请求头必须携带**稳定的用户 ID**，切勿使用电子邮箱地址。例如使用 oauth2-proxy 时，请配置 `X-Auth-Request-User`，而不是 `X-Auth-Request-Email`。

该身份标识会直接作为作者键写入 Markdown（`by <key>`）以及 `.threads/authors.json`，而 `authors.json` 会被嵌入站点的每一个页面中。如果此处使用邮箱地址，会导致邮箱对所有读者公开并永久留存于 Git 历史记录中。因此，在 `docmd serve` 下，若身份标识形似邮箱地址，所有写入操作都会被以 `threads/email-identity` 拒绝；读取操作仍以匿名访客方式正常进行（无草稿），服务端仅记录一条不含具体邮箱值的警告日志。

未携带身份请求头的请求可以浏览讨论，但无法写入：所有写入会被以 `threads/no-identity` 拒绝。

显示名称和头像来源于 `.threads/authors.json`。每位评论者可在身份面板中设置自己的资料，且仅能修改自己的条目。若尚无条目，则直接展示作者键。

::: callout warning "仅信任由反向代理控制的请求头" icon:shield-alert
请参阅[反向代理后的身份识别](../deployment/docmd-serve#plugin-actions-identity-behind-a-reverse-proxy)。如果客户端可以自行伪造该请求头，任何人都能冒充他人发表评论。
:::

### 权限控制

在 `docmd serve` 下适用以下权限规则：

* 评论可由其作者编辑或删除；无作者键的评论仅可由管理员编辑或删除。
* 当某讨论串中的所有已发布评论均属于同一作者时，该作者可删除整个讨论串。
* 删除已有回复的讨论串首条评论会连带移除整个讨论串，因此仅限管理员执行。
* 标记解决讨论遵循 `permissions.resolve` 配置：`"anyone"`（默认）允许所有已认证评论者解决，`"author"` 仅允许讨论发起者解决。
* 已发布的评审可由其作者丢弃。
* 在 `permissions.admins` 中按作者键列出的管理员可以对任何人的评论与评审执行上述操作，但不能修改他人的个人资料。
* 你始终可以任意修改自己的草稿。

被拒绝的操作会返回 `threads/forbidden`。前端界面会自动隐藏无权使用的按钮，且管理员列表绝不会下发到浏览器端。

在 `docmd dev` 模式下不启用权限限制。

## Git 同步

配置 `git` 选项后，`docmd serve` 下的每一次评审发布都会生成一条 Git 提交并推送至指定分支，同时服务端会定时拉取该分支以同步他人的修改。在 `docmd dev` 下此选项会被忽略（服务端仅打印一行提示日志，不执行任何 Git 命令）。

```json "docmd.config.json"
{
  "plugins": {
    "threads": {
      "git": {
        "branch": "main"
      }
    }
  }
}
```

启动服务器时提供具有分支推送权限的访问令牌：

```bash
DOCMD_THREADS_GIT_TOKEN=<token> npx @docmd/core serve
```

配置了 `git` 但未设置（或为空）`DOCMD_THREADS_GIT_TOKEN` 时，`docmd serve` 将拒绝启动。令牌通过 Git 凭据助手（用户名固定为 `x-access-token`）传递，绝不会出现在命令行参数、远程仓库 URL、文件、日志或报错信息中。请使用 HTTPS 协议的远程仓库，因为凭据助手仅响应 HTTPS。

### 发布流程

1. 拉取目标分支并将服务端工作区重置到最新提交。
2. 如同无 Git 模式一样，将评审内容写入对应页面。
3. 生成一条包含受影响页面与评审记录文件的提交。评论者作为提交作者（Author），`git.committer` 作为提交者（Committer）。
4. 将提交推送到目标分支。

提交主题为评审标题后附加 `git.skipDeployMarker`（默认 `[skip ci]`），方便 CI 跳过纯评论变更的重新部署。若填写了评审摘要，则作为提交正文。

丢弃已发布的评审会产生一条额外提交：`revert(threads): discard review "<title>" [skip ci]`，作者为执行丢弃操作的用户。丢弃自己未发布的评审不会产生提交。

如果推送因远程分支已更新而被拒绝，服务端会重新拉取、在最新提交上重新应用该评审并重试推送，最多尝试 3 次。若仍失败（或拉取、提交失败），评论者会收到 `threads/push-failed` 错误。系统不会留下半成品状态：评审仍保持未发布状态且保留所有评论，可随时重试发布。

开启 Git 同步后，修改显示名称或头像会暂存在个人日志中，随下一次发布一并提交。如果仅有资料变更，也会计为 1 项未发布修改，提交信息为 `<name> updated their profile [skip ci]`。

### 拉取他人变更

服务端每隔 `git.pullSeconds`（默认 60 秒）拉取一次目标分支。检测到分支更新后，会重置本地工作区并重新构建受影响部分：若所有改动均为 Markdown 页面编辑，则仅增量重建改动页面，否则重建整站。拉取或重建失败会记录单行日志并在下一个周期自动重试。草稿日志被 Git 忽略，重置工作区时不受影响。

::: callout warning "服务端独占其工作区" icon:git-branch
每次发布、丢弃和拉取都会将服务端工作区重置为远程分支状态。请勿直接在服务端工作目录中手动修改文件，所有改动均应提交并推送至远程分支。
:::

### 启动检查

由于服务端会重置工作区，如果启动时检测到本地工作区存在远程分支尚未包含的改动，`docmd serve` 会报错（`threads/config`）并拒绝启动：

* 已跟踪文件的未提交修改；
* 文档源目录下未跟踪的页面、`.threads/authors.json` 或评审记录文件；
* 尚未推送到远程分支的本地提交。

错误信息会列出具体文件与提交。被 `.gitignore` 忽略的文件和其他无关的未跟踪文件不受影响；仅仅落后于远程分支的工作区也可正常启动。

如需保留并推送这些待处理的本地改动，可在启动时附加一次 `DOCMD_THREADS_GIT_COMMIT_PENDING=1`（或 `true`）。服务端会将本地提交以及上述未提交改动（合并为一条提交）变基到远程分支顶端并推送，成功后再移动本地检出状态。若过程失败（如冲突或推送被拒），工作区会保持原样且服务端不启动。该功能需要 Git 2.40 及以上版本。

### 提交作者邮箱

默认情况下，提交作者的邮箱为 `<author key>@threads.invalid`，评论者的身份标识绝不会被当作邮箱使用。

如需使用评论者的真实邮箱，可将 `git.authorEmailHeader` 设为反向代理传入的邮箱请求头（例如 `X-Auth-Request-Email`）。该请求头仅在 `docmd serve` 生成该评论者的提交时读取，且仅写入 Git 提交作者字段，不会保存在任何文件、日志、错误或响应中。若请求头缺失或格式无效，则自动回退到 `@threads.invalid`。

仅当你的反向代理会剥离客户端自行伪造的同名请求头时，才应配置 `authorEmailHeader`。

### 频率与长度限制

两项基础限制用于防止失控脚本或自动化代理刷屏（并非内容审核功能）：

* `limits.maxCommentChars`（默认 `5000`）：单条评论正文的最大字符数（按 Unicode 码点计数），适用于新建讨论、回复和编辑。超长内容会被以 `threads/limit-chars` 拒绝。
* `limits.commentsPerMinute`（默认 `10`）：单个作者键在任意 60 秒内允许新增的讨论和回复总数。超出后会被以 `threads/rate-limited` 拒绝。编辑、删除、解决、表情回应和评审操作不计入此限额。

被拒绝的评论不会被保存，输入框会保留已输入的内容并给出简短提示（如字数超限或评论过快）。

计数器保存在内存中，服务端重启时清零。这两项限制在 `docmd dev` 和 `docmd serve` 下均生效。

## 选项参考

所有选项均配置在 `plugins.threads` 下。若存在非法值，系统会报告指明具体选项名的 `threads/config` 错误，且 `docmd serve` 不会启动。

| 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `sidebar` | `boolean` | `false` | 在独立侧边面板中展示讨论，而非紧邻高亮文本行内展示。 |
| `devOnly` | `boolean` | `true` | 在静态构建中排除客户端资源。设为 `false` 可强制打包。 |
| `autoPublish` | `false` 或 object | `{ "seconds": 180, "startOn": true }` | 设为 `false` 时全站仅启用手动汇总发布模式。 |
| `autoPublish.seconds` | `number` | `180` | 自动模式下，最后一次改动后等待多少秒自动发布。必须为正数。 |
| `autoPublish.startOn` | `boolean` | `true` | 新评论者初始是否处于自动发布模式。 |
| `permissions.admins` | `string[]` | `[]` | 在 `docmd serve` 下可修改或丢弃任何人评论与评审的管理员作者键列表。 |
| `permissions.resolve` | `"anyone"` 或 `"author"` | `"anyone"` | 在 `docmd serve` 下谁有权将讨论标记为已解决。 |
| `limits.maxCommentChars` | `integer` | `5000` | 单条评论正文的最大字符数。必须为正整数。 |
| `limits.commentsPerMinute` | `integer` | `10` | 每个作者键每分钟允许新增的讨论和回复上限。必须为正整数。 |
| `reactions.emoji` | `string[]` | GitHub 默认八个：👍 👎 😄 🎉 😕 ❤️ 🚀 👀 | 快捷表情列表：1 至 20 个不重复的单个 Emoji。详见[表情回应配置](#reactions)。 |
| `reactions.restricted` | `boolean` | `false` | 设为 `true` 时仅允许列表内的表情并拒绝其他表情；`false` 会提供 **+** 完整表情选择器。 |
| `profileUrl` | `string` 或 `null` | `null` | 包含 `{id}` 的绝对 `http` 或 `https` 个人主页 URL 模板。详见[个人主页链接](#profile-links)。 |
| `git` | object 或 `null` | `null` | [Git 同步](#git-sync)配置，仅在 `docmd serve` 下生效。省略或为 `null` 时关闭。 |
| `git.branch` | `string` | 无（必填） | 用于提交和拉取的目标分支名。 |
| `git.remote` | `string` | `"origin"` | 用于拉取和推送的远程仓库名。 |
| `git.skipDeployMarker` | `string` | `"[skip ci]"` | 自动追加在每次提交主题末尾的标记。 |
| `git.pullSeconds` | `number` | `60` | 定时拉取间隔秒数。必须为正数。 |
| `git.authorEmailHeader` | `string` | 无 | 携带评论者邮箱用于提交作者信息的请求头名。不能为 `cookie` 或 `set-cookie`。 |
| `git.committer.name` | `string` | `"docmd threads"` | Git 提交者（Committer）名称。 |
| `git.committer.email` | `string` | `"threads@docmd.invalid"` | Git 提交者（Committer）邮箱。 |

`git.branch` 和 `git.remote` 不能以 `-` 开头。

| 环境变量 | 说明 |
| :--- | :--- |
| `DOCMD_THREADS_GIT_TOKEN` | 用于拉取和推送的访问令牌。在 `docmd serve` 下启用 `git` 时必填。 |
| `DOCMD_THREADS_GIT_COMMIT_PENDING` | 设为 `1` 或 `true` 时，启动时自动提交并推送工作区中的待处理改动，而不是拒绝启动。其他任何非空值均视为错误。 |

### 完整配置示例

```json "docmd.config.json"
{
  "serve": {
    "actions": {
      "enabled": true,
      "origins": ["https://docs.example.com"],
      "identityHeader": "x-auth-request-user"
    }
  },
  "plugins": {
    "threads": {
      "sidebar": true,
      "autoPublish": { "seconds": 180, "startOn": true },
      "permissions": {
        "admins": ["alice"],
        "resolve": "author"
      },
      "limits": { "maxCommentChars": 5000, "commentsPerMinute": 10 },
      "git": {
        "branch": "main",
        "remote": "origin",
        "skipDeployMarker": "[skip ci]",
        "pullSeconds": 60,
        "authorEmailHeader": "x-auth-request-email",
        "committer": { "name": "docmd threads", "email": "threads@docmd.invalid" }
      }
    }
  }
}
```

```bash
DOCMD_THREADS_GIT_TOKEN=<token> npx @docmd/core serve
```

### 错误码

返回给页面的错误信息均以 `threads/<code>: ` 开头：

| 错误码 | 触发场景 |
| :--- | :--- |
| `threads/config` | 某个配置项的值无效；启用了 `git` 但未提供 `DOCMD_THREADS_GIT_TOKEN`；或[启动检查](#git-sync-startup-check)发现本地存在未推送到远程分支的改动。 |
| `threads/no-identity` | 在 `docmd serve` 下发起写入请求时缺少身份请求头。 |
| `threads/email-identity` | 在 `docmd serve` 下发起写入请求时，身份值形似电子邮箱地址。请将 `serve.actions.identityHeader` 指向用户 ID 请求头。 |
| `threads/forbidden` | 评论者无权执行此操作。详见[权限控制](#under-docmd-serve-permissions)。 |
| `threads/not-found` | 目标讨论串或评论不存在。 |
| `threads/invalid` | 请求缺少必填字段或参数值非法。 |
| `threads/empty-review` | 在没有任何待发布草稿的情况下调用了发布操作。 |
| `threads/push-failed` | Git 同步拉取、提交或推送失败。评审保持不变，可重新发布。 |
| `threads/limit-chars` | 评论正文超过了 `limits.maxCommentChars` 限制。 |
| `threads/reaction-not-allowed` | `reactions.restricted` 为 `true` 且所用表情不在 `reactions.emoji` 列表中。 |
| `threads/rate-limited` | 作者在过去一分钟内新增的讨论和回复数超过了 `limits.commentsPerMinute`。 |

### 插件写入的文件

所有文件均位于文档源目录下的 `.threads/` 文件夹中：

| 路径 | 内容 | 是否纳入 Git |
| :--- | :--- | :--- |
| `.threads/drafts/` | 每位评论者一份独立的草稿日志。 | 否：目录内自带 `.gitignore`。 |
| `.threads/reviews/<id>.json` | 每次已发布评审的记录（作者、标题、摘要、日期及变更清单），用于列表展示与撤销。 | 是 |
| `.threads/authors.json` | 每个作者键对应的显示名称、头像和[个人主页链接偏好](#the-profile-link-setting)，会嵌入每个页面。 | 是 |

```json ".threads/authors.json"
{
  "alice": {
    "name": "Alice",
    "avatarUrl": "https://example.com/avatars/alice.png"
  }
}
```

## Actions API

页面通过以下[插件动作](../development/building-plugins)与服务端交互，可使用 `docmd.call()` 调用：

| 动作名称 | 说明 |
| :--- | :--- |
| `threads:get-threads` | 获取页面已发布的讨论串及调用者本人的草稿，并标记孤立讨论。 |
| `threads:add-thread` | 起草新讨论串及其首条评论。 |
| `threads:add-comment` | 起草一条回复评论。 |
| `threads:edit-comment` | 起草对评论的编辑修改。 |
| `threads:delete-comment` | 起草删除单条评论。 |
| `threads:delete-thread` | 起草删除整个讨论串及其高亮标记。 |
| `threads:resolve-thread` | 起草标记解决或重新打开讨论。 |
| `threads:toggle-reaction` | 起草添加或移除表情回应。 |
| `threads:whoami` | 获取调用者身份信息与草稿日志。 |
| `threads:set-mode` | 在 `auto` 和 `collect` 模式间切换。 |
| `threads:update-review` | 设置调用者当前未发布评审的标题与摘要。 |
| `threads:publish-review` | 将调用者的所有草稿作为一次评审发布。 |
| `threads:discard-review` | 丢弃调用者未发布的评审，或撤销已发布的评审。 |
| `threads:list-reviews` | 按时间倒序返回全部评审列表。 |
| `threads:get-authors` | 读取 `authors.json` 的内容。 |
| `threads:upsert-author` | 更新调用者的显示名称、头像与个人主页链接偏好。 |
