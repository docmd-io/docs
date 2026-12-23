---
title: "静态资源管理"
description: "在 docmd 中通过 assets/、public/ 以及共享多项目工作区资源目录管理静态 CSS、JavaScript、字体与图片。"
---

`docmd` 对静态资源采用“镜像与映射（Mirror & Map）”架构，确保本地开发时的文件路径与生产编译输出完全一致。

## 目录结构

默认情况下，`docmd` 会处理位于项目根目录的 `assets/` 目录：

```bash
my-docs/
  ├── assets/          # 源静态资源（图片、字体、CSS、JS）
  │   ├── css/
  │   ├── js/
  │   └── images/
  ├── docs/            # Markdown 文档内容
  ├── docmd.config.json
  └── site/            # 编译后的生产输出（自动镜像）
```

## 自动资源镜像

当你运行 `npx @docmd/core build` 或 `npx @docmd/core dev` 时：

1. **镜像逻辑**：`assets/` 目录下的全部内容会递归复制到 `site/assets/`。
2. **构建稳定性**：资源复制采用经过加固的异步复制引擎，内置指数退避重试机制，可有效避免 macOS 和 SSD 卷上的文件系统锁错误。
3. **路径引用**：在 Markdown 和配置文件中请使用**根相对路径**引用资源：
    ```markdown
    ![架构图](/assets/images/architecture.png)
    ```

## 自定义 CSS 与 JS 集成

通过 `docmd.config.json` 中的 `theme` 配置，在所有页面引入自定义样式表或脚本资源：

```json "docmd.config.json"
{
  "theme": {
    "customCss": ["/assets/css/branding.css"],
    "customJs": ["/assets/js/analytics.js"]
  }
}
```

::: callout tip "面向 AI 索引器的资源组织建议" icon:lightbulb
* **结构化子目录**：将 `/css`、`/js` 和 `/images` 分开存放。清晰的目录划分有助于 AI 代理快速定位相关样式与静态资源。
* **具象化文件名**：相比于 `image1.png` 这类泛化命名，使用 `authentication-flow-diagram.png` 这样具有描述性的文件名可以为搜索引擎和 `llms.txt` 爬虫提供更丰富的语义上下文。
:::

## 根目录公共静态资源（`public/` 与 `static`）

对于必须直接位于网站根目录（而非 `/assets/` 下）的静态文件（如 `robots.txt`、`CNAME`、`funding.json`、favicon 或域名级清单文件），`docmd` 提供了开箱即用的**根目录静态资源**管线。

### 零配置自动检测

只需在项目根目录（或 `docs/` 内容目录内）创建一个 `public/` 文件夹：

```bash
my-docs/
  ├── public/                  # 根目录静态资源（零配置）
  │   ├── CNAME                # -> https://example.com/CNAME
  │   ├── robots.txt           # -> https://example.com/robots.txt
  │   ├── funding.json         # -> https://example.com/funding.json
  │   ├── .well-known/
  │   │   └── funding.json     # -> https://example.com/.well-known/funding.json
  │   └── work/
  │       └── fund.json        # -> https://example.com/work/fund.json
  ├── assets/                  # Web 资源（镜像至 /assets/）
  ├── docs/                    # Markdown 文档
  ├── docmd.config.json
  └── site/                    # 编译输出目录
```

`public/` 中的所有文件及嵌套子目录都会按原样直接复制到输出根目录（`site/`），完整保留目录层级。

### 自定义静态路径

你也可以通过 `docmd.config.json` 中的 `static` 属性，自定义要复制到站点根目录的文件或目录：

```json "docmd.config.json"
{
  "static": ["work", "funding.json", "CNAME"]
}
```

* **保留目录层级**：指定类似 `"work"` 的目录会完整保留在 `site/work/...`（例如 `work/fund.json` 将对应 `https://example.com/work/fund.json`）。
* **支持单条或多条路径**：可传入单个字符串，也可传入包含多个目录或单个文件的字符串数组。
* **容错构建**：若某个配置的路径在磁盘上不存在，`docmd` 会打印警告（`[static] Configured path "..." does not exist, skipping.`）并正常完成构建，不会中断流程。
* **关闭复制**：将 `"static": false` 即可完全禁用根目录静态资源复制。

### 开发服务器实时同步

使用 `docmd dev` 进行本地开发时，开发服务器会自动监听 `public/` 以及所有已配置的 `static` 目录。新增、修改或删除文件都会即时触发重建并刷新浏览器预览。
