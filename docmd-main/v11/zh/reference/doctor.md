---
title: "Doctor 与安全审计"
description: "运行 docmd doctor 检查配置文件、失效链接、标题锚点、构建引擎、插件，并通过 lite-audit 进行静态安全审计。"
type: reference
---

`docmd doctor` 是内置的工作区感知诊断与静态安全审计工具，底层由 [`lite-audit`](/lite-audit/) 驱动。你可以在本地或 CI 中运行它，在部署前提前发现失效链接、非法配置键、缺失静态资源、凭据泄露以及不安全的 HTML 模式。

![Doctor 诊断与静态安全扫描示意图](/assets/images/docs/doctor-security-audit.webp){.size-large .align-centre}

## 运行 doctor

```bash
# 对当前站点或整个工作区执行全面诊断
npx @docmd/core doctor

# 自动修复支持安全修复的问题
npx @docmd/core doctor --fix

# 输出结构化 JSON 供 CI 流水线解析
npx @docmd/core doctor --json
```

每次 `docmd build` 完成后，如果检测到潜在问题，会自动在末尾附带一行简明的 doctor 摘要（若全部检查通过则保持静默）。

## 检查范围

| 检查类别 | 具体检查项 |
| :--- | :--- |
| **配置与 Schema** | 按 `docmd.schema.json` 校验 `docmd.config.*`，标记未知或已废弃的键，并校验工作区根路径与前缀规则。 |
| **链接与标题锚点** | 检查单站点及多项目工作区中的所有内部链接、`#heading` 锚点以及导航条目。 |
| **本地资源与容器** | 确认引用的图片、`playground` 的 `src` 脚本、基于文件的 `diff` 路径以及 `public/` 静态资源均存在于磁盘上。 |
| **路由与孤立页面** | 检测重复的输出路由以及未被任何导航或链接引用的孤立 Markdown 文件。 |
| **构建引擎与插件** | 验证当前启用的执行引擎（`js`、`rust` 原生二进制或 `python` >= 3.8）、插件描述符以及图标/模型缓存。 |
| **安全与隐私（`lite-audit`）** | 扫描凭据/API 密钥泄露、不安全的内联脚本或 `javascript:` URL、路径穿越风险以及非预期的遥测泄露。 |

## 在 CI 流水线中运行

在 GitHub Actions 中为 `build` 添加 `--strict` 或运行 `doctor --json`，当出现失效链接或安全隐患时自动拦截 Pull Request：

```yaml ".github/workflows/docs.yml"
- name: Build and audit documentation
  run: |
    npx @docmd/core build --strict
    npx @docmd/core doctor
```

## 相关内容

::: grids
    ::: grid
        ::: tile "lite-audit 库" url:"/lite-audit/" icon:"shield-check" description:"了解驱动 docmd doctor 的独立静态安全与隐私审计工具。" /:::
    :::
    ::: grid
        ::: tile "安全与 HTML 策略" url:"../configuration/security.md" icon:"lock" description:"配置 HTML 净化策略、严格链接校验与 security.allowEnv。" /:::
    :::
:::
