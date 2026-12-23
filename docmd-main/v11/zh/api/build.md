---
title: "构建与工作区 API"
description: "Node.js 编程式 API：涵盖类型化配置、静态站点构建、实时编辑器导出以及多项目工作区编排。"
type: reference
---

在 Node.js 脚本或自定义 CI 工具中导入 `@docmd/core`，即可通过编程方式校验配置、编译单个文档站点、导出实时编辑器产物，或编排多项目工作区。

## 安装

```bash
npm install -D @docmd/core
```

## 类型化配置辅助函数

`@docmd/core` 和 `@docmd/api` 均导出了 `defineConfig()`，可提供严格的 TypeScript 自动补全，并及时捕获根级配置键的拼写错误：

```typescript "docmd.config.ts"
import { defineConfig } from '@docmd/core';

export default defineConfig({
  title: 'Acme Docs',
  template: 'default',
  theme: { palette: 'indigo', appearance: 'system' },
  cloud: { projectId: 'docmd_your_project_id', assistant: true }
});
```

## 静态站点构建

使用 `buildSite(configPath, options)` 以编程方式编译文档站点：

```typescript
import { buildSite } from '@docmd/core';

await buildSite('./docmd.config.json', {
  isDev: false,
  offline: false,
  zeroConfig: false
});
```

## 实时编辑器构建

使用 `buildLive(options)` 编译独立的 `@docmd/live` 编辑器产物：

```typescript
import { buildLive } from '@docmd/core';

await buildLive({
  serve: false,
  port: 3000
});
```

## 多项目工作区函数

`@docmd/core` 导出了四个工作区编排辅助函数：

- **`isWorkspace(config)`**：当配置对象声明了 `workspace.projects` 时返回 `true`。
- **`detectWorkspace(configPath)`**：解析并规范化工作区根配置（返回 `WorkspaceRootConfig | null`）。
- **`buildWorkspace(config, options)`**：将工作区内的所有项目编译到统一的输出目录。
- **`devWorkspace(config, options)`**：启动工作区开发服务器，支持按项目精确热重建。

```typescript
import { detectWorkspace, buildWorkspace } from '@docmd/core';

const workspace = await detectWorkspace('./docmd.config.json');
if (workspace) {
  await buildWorkspace(workspace, { quiet: false });
}
```

## 自定义 CI 流水线示例

在编译静态站点前，先从外部 Schema 生成 Markdown 文件：

```typescript
import { buildSite } from '@docmd/core';
import { writeFile } from 'node:fs/promises';

await writeFile('./docs/generated-status.md', '---\ntitle: Status\n---\n\nAll systems operational.');
await buildSite('./docmd.config.json');
```

## 相关内容

::: grids
    ::: grid
        ::: tile "插件 SDK" url:"./plugins.md" icon:"puzzle" description:"使用 definePlugin() 直接接入构建生命周期。" /:::
    :::
    ::: grid
        ::: tile "Node 与运行时工具" url:"./node.md" icon:"server" description:"了解 URL 辅助函数、插件加载器与执行引擎注册。" /:::
    :::
:::
