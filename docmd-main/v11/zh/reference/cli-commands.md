---
title: "CLI 命令"
description: "docmd 全部 14 个 CLI 命令、全局选项、构建缓存参数、诊断工具与 Agent Skills 管理的完整参考。"
type: reference
---

你可以通过 `npx @docmd/core <command>`（本地或全局安装后可直接使用 `docmd <command>`）运行 `docmd`。全部 14 个命令均共享一致的全局选项，并会自动发现 `docmd.config.jsonc`、`docmd.config.json`、`docmd.config.ts` 或 `docmd.config.js`。

## 命令速览

| 命令 | 用途 |
| :--- | :--- |
| `init` | 初始化一个新的 v0.11 文档项目脚手架 |
| `dev` | 启动本地热重载开发服务器 |
| `build` | 编译静态生产构建产物至 `./site/` |
| `serve` | 执行一次构建并提供生产 HTTP 服务以及可选的 `/mcp` 与插件动作 |
| `live` | 启动或导出浏览器端实时编辑器工作室 |
| `doctor` | 审计配置、链接、引擎、插件与静态安全（`lite-audit`） |
| `skills` | 安装、更新、查看或移除 AI Agent Skills（`@docmd/skills`） |
| `validate` | 校验 Markdown 文件、相对路径链接与 `src` 文件引用 |
| `migrate` | 从 20 个平台自动迁移或升级旧版配置（`--upgrade`） |
| `deploy` | 生成托管部署配置（Cloudflare、GitHub Pages、Vercel、Netlify、Docker、NGINX、Caddy） |
| `add` / `remove` | 安装或卸载官方 `@docmd/plugin-*` 与 `@docmd/template-*` 包 |
| `mcp` | 启动本地 stdio Model Context Protocol（MCP）服务器 |
| `stop` | 停止后台运行中的 `docmd dev` 或 `docmd serve` 进程 |

## 全局选项

| 参数 | 说明 |
| :--- | :--- |
| `-c, --config <path>` | 指定配置文件路径（省略时自动发现） |
| `--cwd <dir>` | 在指定工作目录中执行命令 |
| `--strict` | 将警告和校验问题视为致命错误并返回非零退出码 |
| `-V, --verbose` | 打印详细的构建、引擎与安装器诊断日志 |
| `--json` | 输出机器可读的 JSON 格式结果（适用于 `doctor`、`validate`） |
| `-v, --version` | 打印当前 `@docmd/core` 版本号 |
| `-h, --help` | 打印命令帮助信息 |

## 初始化项目

```bash
npx @docmd/core init [-y | --yes] [--force]
```

创建 `docmd.config.json`（包含 `$schema`、`template`、`theme` 和顶层 `cloud`）、`docs/index.md`、`.gitignore` 以及 `package.json` 脚本。传入 `-y` 可非交互式接受全部默认值，传入 `--force` 可覆盖已有文件。

## 开发服务器

```bash
npx @docmd/core dev [-p, --port 3000] [--host 127.0.0.1] [--no-open] [--strict]
```

构建你的站点（或工作区）、监听文件变化并执行增量重建、自动打开浏览器预览；若 `3000` 端口已被占用则自动顺延端口。

## 生产构建

```bash
npx @docmd/core build [--offline] [--no-cache] [--force] [--strict]
```

编译优化后的 HTML、CSS、JS、搜索索引、`llms.txt`、`sitemap.xml`、RSS 订阅源与 OKF 知识包并输出到 `./site/`。默认自动利用 `.docmd/` 增量缓存；传入 `--no-cache` 或 `--force` 执行全新冷构建，传入 `--offline` 将 Mermaid 与静态资源打包至本地，不产生外部 CDN 请求。

## 生产服务器

```bash
npx @docmd/core serve [-p, --port 3000] [--host 127.0.0.1]
```

执行一次生产构建并启动静态文件服务，内置 `/healthz` 健康检查端点，以及可选的 WebSocket 插件动作（`threads`）和 HTTP MCP 端点。详见[生产服务器](../deployment/docmd-serve.md)。

## 实时编辑器

```bash
npx @docmd/core live [--build-only]
```

按需自动安装 `@docmd/live` 并启动双栏浏览器实时编辑器。传入 `--build-only` 可导出独立可托管的静态实时编辑器构建包。详见[实时编辑器](./live-api.md)。

## 诊断与安全审计

```bash
npx @docmd/core doctor [--fix] [--json]
```

针对单站点或工作区执行全面诊断，检查配置 Schema、内部链接、标题锚点、本地资源、构建引擎、插件以及内置 `lite-audit` 静态安全与隐私规则。详见[Doctor 与安全审计](./doctor.md)。

## Agent Skills 管理

```bash
npx @docmd/core skills [install | update | status | remove] [--global] [--dev] [--all] [--target <dir>]
```

将 `@docmd/skills`（`docmd-skills`、`docmd-writer`、`docmd-dev`）安装或同步到 `.agents/skills`、`.cursor/skills`、`.claude/skills`、`.github/skills`、`.gemini/skills` 或 `.windsurf/skills`。详见 [Agent Skills](./skills.md)。

## 校验内容

```bash
npx @docmd/core validate [--strict] [--json]
```

无需运行完整站点构建，直接校验 Markdown frontmatter、相对路径链接、标题锚点以及容器的 `src` 文件引用。

## 迁移与升级

```bash
npx @docmd/core migrate [--auto | --from <platform> | --upgrade] [--dry-run]
```

支持从 20 个文档平台迁移（`--docusaurus`、`--mkdocs`、`--vitepress`、`--starlight`、`--mintlify`、`--gitbook`、`--nextra`、`--fumadocs` 等），或使用 `--upgrade` 升级旧版 `docmd` 配置。详见[迁移指南](../migration/index.md)。

## 生成部署配置

```bash
npx @docmd/core deploy [--cloudflare | --github-pages | --vercel | --netlify | --docker | --nginx | --caddy] [--force]
```

生成开箱即用的部署清单、CI 工作流（含 `.docmd` 与语义模型缓存配置）以及边缘重定向规则。详见 [Deployer 部署工具](../deployment/deployer.md)。

## 管理插件与模板

```bash
npx @docmd/core add <name>
npx @docmd/core remove <name>
```

安装或卸载官方 `@docmd/plugin-*` 和 `@docmd/template-*` 包，并自动同步更新 `docmd.config.json`。

## MCP 服务器

```bash
npx @docmd/core mcp
```

通过 stdio 启动本地 Model Context Protocol 服务器，让 IDE 和 AI 助手可以直接检索、读取和校验你的文档。详见 [MCP 服务器](./mcp-server.md)。

## 停止后台服务

```bash
npx @docmd/core stop [-p, --port <number>] [--force]
```

安全终止后台残留的 `docmd dev` 或 `docmd serve` 进程。

## 相关内容

::: grids
    ::: grid
        ::: tile "Doctor 与安全审计" url:"./doctor.md" icon:"shield-check" description:"深入了解 docmd doctor 诊断项与 lite-audit 安全规则。" /:::
    :::
    ::: grid
        ::: tile "Agent Skills" url:"./skills.md" icon:"bot" description:"为 Cursor、Claude、Copilot 和 Antigravity 安装官方 docmd 技能包。" /:::
    :::
    ::: grid
        ::: tile "构建与工作区 API" url:"../api/build.md" icon:"code-2" description:"在 Node.js 脚本中以编程方式调用 docmd 构建。" /:::
    :::
:::
