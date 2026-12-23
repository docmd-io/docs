---
title: "多项目工作区"
description: "将多个独立文档项目、配套程序库和模板演示站编译为统一站点，共享静态资源并配备项目切换器。"
type: guide
---

工作区（Workspaces）可将同一仓库中的多个文档项目编译至统一的 `site/` 输出目录，并挂载在不同的 URL 前缀下（例如 `/`、`/sdk/`、`/cli/`）。每个子项目自动继承根级默认配置，只需覆写各自独有的设置。

![多项目工作区架构图](/assets/images/blog/multi-repo-workspaces.webp){.size-large .align-centre}

## 目录结构

::: filetree "工作区仓库"
my-docs/
  assets/ # 所有项目共享的 Logo、CSS 与图片资源
  main-docs/
    docmd.config.json # 子项目级覆写配置
    index.md
  sdk-docs/
    docmd.config.json
    index.md
  **docmd.config.json** # 根工作区清单
  package.json
:::

## 工作区配置

在根级 `docmd.config.json` 的顶层 `workspace` 字段下声明子项目。根级配置中的任意键（`template`、`theme`、`cloud`、`layout.banners`、`plugins`）均会自动作为所有子项目的默认回退值：

```json "docmd.config.json"
{
  "workspace": {
    "switcher": {
      "enabled": true,
      "position": "sidebar-top",
      "showPath": false
    },
    "projects": {
      "Core": [
        { "prefix": "/", "src": "main-docs", "title": "Docs", "tag": "v0.11" }
      ],
      "Libraries": [
        { "prefix": "/sdk", "src": "sdk-docs", "title": "SDK Reference" }
      ],
      "Demos": [
        { "prefix": "/demo-dark", "src": "demos/dark", "title": "Dark Demo", "hidden": true }
      ]
    }
  },
  "template": "default",
  "theme": { "appearance": "system", "palette": "default" }
}
```

### 工作区选项

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `workspace.projects` | `object \| array` | 必填 | 分组映射（`{ "Group": [...] }`）、扁平数组或 `[{ group, items }]`。必须且只能有一个项目声明 `prefix: "/"`。 |
| `workspace.assets` | `string` | `"assets"` | 所有子项目共同继承的共享资源目录。 |
| `workspace.switcher.enabled` | `boolean` | `true` | 当存在两个及以上项目时显示项目切换器下拉菜单。 |
| `workspace.switcher.position` | `string` | `"sidebar-top"` | 摆放位置：`"sidebar-top"`、`"sidebar-bottom"`、`"options-menu"` 或 `"header"`。 |
| `workspace.switcher.showPath` | `boolean` | `false` | 在项目切换器下拉菜单中于项目标题旁显示 URL 前缀（别名 `showPrefix`）。默认仅显示简洁标题。 |

### 项目条目字段

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :---: | :--- |
| `prefix` | `string` | 是 | 唯一的 URL 路由前缀（根项目为 `"/"`）。 |
| `src` | `string` | 是 | 存放该项目内容及可选 `docmd.config.json` 的相对目录。 |
| `title` | `string` | 否 | 在项目切换器中展示的标题。 |
| `icon` | `string` | 否 | 可选的 Lucide 图标名称。 |
| `tag` | `string \| object` | 否 | 状态徽章（例如 `"beta"` 或 `{ "text": "New", "color": "green" }`；别名 `badge`）。 |
| `hidden` | `boolean` | 否 | 正常编译该项目，但除非当前正访问该项目，否则不在切换器中列出。 |

## 配置级联规则

配置项按从低到高的三层优先级依次解析：

1. **根工作区 `docmd.config.json`**：跨所有项目的全局默认配置。
2. **子项目 `docmd.config.json`**：针对当前子项目覆写根级配置。
3. **子项目 `navigation.json`**：始终对该子项目的侧边栏拥有最高优先级。

## 共享资源与构建工作流

根目录 `assets/` 中的共享文件会自动复制到每次构建中；若子项目的本地 `assets/` 中存在相同相对路径的文件，则会覆写共享文件。

::: code-group
```bash [本地开发]
npx @docmd/core dev
```
```bash [生产构建]
npx @docmd/core build
```
:::

在 `dev` 模式下，修改文件只会触发受影响子项目的精准热重建；在 `build` 模式下，所有子项目会合并输出至根级 `out` 目录（`site/`）。

## 约束条件

- 必须且仅能有一个项目声明 `prefix: "/"`。
- 每个项目的 `prefix` 必须全局唯一。
- 仅在根级 `docmd.config.json` 中配置 `out`，不要在子项目配置中指定。

## 相关内容

::: grids
    ::: grid
        ::: tile "版本管理" url:"./versioning.md" icon:"git-branch" description:"在任意工作区子项目中叠加多版本文档。" /:::
    :::
    ::: grid
        ::: tile "工作区与多语言博客实战" url:"../blog/multi-repo-workspaces.md" icon:"newspaper" description:"看看 docs.docmd.io 如何整合工作区、多版本与 4 种语言。" /:::
    :::
:::
