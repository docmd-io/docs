---
title: "环境变量"
description: "了解如何通过 security.allowEnv、env.* 与 DOCMD_VAR_* 模式，将 CI/CD 和系统环境变量安全传入 docmd 文档与配置。"
---

你可以将 CI/CD 和构建期环境变量安全地注入 Markdown 正文与配置字符串中。为防止意外泄露敏感凭据，`docmd` 仅暴露以 `DOCMD_VAR_` 为前缀的环境变量，或在 `security.allowEnv` 中显式列入白名单的变量。

## 访问白名单环境变量

在 `docmd.config.json` 的 `security.allowEnv` 中声明允许访问的环境变量，随后通过 `env.` 前缀读取：

```json "docmd.config.json"
{
  "security": {
    "allowEnv": ["ENVIRONMENT", "GITHUB_RUN_ID", "GITHUB_REF_NAME"]
  }
}
```

```markdown
当前部署环境：**\{{ env.ENVIRONMENT || 'development' }}**。
构建 ID：`\{{ env.GITHUB_RUN_ID || 'local' }}`
分支：`\{{ env.GITHUB_REF_NAME || 'main' }}`
```

### 默认回退值

本地开发时可能未设置某些环境变量，建议始终配合 `||` 提供合理的回退默认值：

```markdown
连接预发布网关：
`\{{ env.STAGING_GATEWAY_URL || "https://sandbox.gateway.io" }}`
```

## 零前缀自动提升

为了在 Markdown 文档中省去 `env.` 前缀，任何以 `DOCMD_VAR_` 开头的环境变量都会自动提升为顶层变量：

```bash
# 在 CI/CD 流水线或 .env 文件中：
export DOCMD_VAR_API_HOST="https://api.production.internal"
export DOCMD_VAR_RELEASE_CHANNEL="beta"
```

在 Markdown 文档中即可直接引用：

```markdown
服务接口地址：`\{{ API_HOST }}`。
当前发布渠道：**\{{ RELEASE_CHANNEL }}**。
```

::: callout info "双重访问语法" icon:layers
这些变量同时也支持使用完整名称引用（例如 `\{{ DOCMD_VAR_API_HOST }}`）。
:::

::: callout warning "敏感凭据与私有密钥警告" icon:shield-alert
切勿通过构建期变量暴露私有 API 密钥或数据库凭据！在 `docmd build` 期间解析的所有内容都会被编译进静态 HTML，任何查看网页源码的人都能直接看到。如果涉及按用户区分的私密凭据，请使用客户端运行时个性化（`window.docmd.var.set`）。
:::

## CI/CD 流水线集成

按照以下步骤将动态构建元数据传入文档构建流水线：

::: steps
::: step "声明流水线环境变量" icon:settings
在部署流水线中导出所需环境变量。为自定义变量加上 `DOCMD_VAR_` 前缀即可直接作为顶层变量访问。
:::

::: step "执行编译构建" icon:terminal
运行 `docmd build`。编译器会自动读取 `process.env` 并注册所有允许访问的变量。
:::

::: step "部署静态产物" icon:cloud
输出目录中的静态 HTML 已完整内联所有构建期环境变量，可直接部署。
:::
::: /steps

### 流水线配置示例

::: tabs
::: tab "GitHub Actions" icon:github
```yaml
name: Deploy Documentation

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Build Documentation
        run: npx @docmd/core build
        env:
          DOCMD_VAR_DEPLOYED_AT: ${{ github.event.head_commit.timestamp }}
          DOCMD_VAR_BUILD_ID: ${{ github.run_id }}
          DOCMD_VAR_COMMIT_SHA: ${{ github.sha }}
          ENVIRONMENT: production
```
::: /tab

::: tab "GitLab CI" icon:gitlab
```yaml
deploy_docs:
  image: node:22
  stage: deploy
  script:
    - npx @docmd/core build
  variables:
    DOCMD_VAR_DEPLOYED_AT: $CI_PIPELINE_CREATED_AT
    DOCMD_VAR_BUILD_ID: $CI_PIPELINE_ID
    ENVIRONMENT: production
  artifacts:
    paths:
      - site/
```
::: /tab
::: /tabs
