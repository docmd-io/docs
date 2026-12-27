---
title: "lite-audit"
description: "CodeQL-aligned AST security, secret, privacy, and supply-chain scanner for JavaScript and TypeScript."
---

# lite-audit

`lite-audit` is an ultra-lightweight, zero-binary static application security testing (**SAST**) engine and CLI for JavaScript, TypeScript, JSX/TSX, EJS templates, package manifests, and GitHub Actions workflows.

While `npm audit` only checks `node_modules` dependency advisories, `lite-audit` parses your first-party source code, git commits, and pull requests into an AST to detect real vulnerabilities in milliseconds, right in your terminal before pushing to GitHub CodeQL.

## Installation

```bash
# Run directly with npx
npx lite-audit

# Or add to project devDependencies
npm install -D lite-audit
pnpm add -D lite-audit
```

## Quick Start

::: code-group
```bash [Terminal CLI]
# Scan the entire repository (badges uncommitted & unpushed lines)
npx lite-audit

# Audit a GitHub Pull Request in-memory without checking out untrusted code
npx lite-audit --pr 42

# Audit only staged changes in a pre-commit hook
npx lite-audit --staged
```

```ts [Programmatic API]
import { auditProject, formatTerminal } from 'lite-audit';

const report = await auditProject({
  cwd: process.cwd(),
  include: ['packages', 'tools'],
  allowedTelemetryPaths: ['packages/analytics/'],
});

console.log(formatTerminal(report));
process.exit(report.exitCode);
```
::: /code-group

## Five Built-in Security & Privacy Packs

1. **CodeQL-Aligned AST Rules (`codeql`)**: 19 CWE-mapped AST analysers catching HTTP `fs` path injection, HTML5 `--!>` bad tag filters, single-pass and chained regex HTML sanitisation, double HTML entity unescaping, missing backslash quote escapes, polynomial ReDoS, DOM/reflected/exception XSS, shell command injection, second-order `git` argument injection, open redirects, dynamic method calls, prototype pollution, and `Math.random()` tokens.
2. **Secret Scanning (`secrets`)**: Detects AWS keys, GitHub PATs, OpenAI and Anthropic keys, npm tokens, Slack tokens, Google API keys, and PEM private keys.
3. **Zero-Telemetry Privacy Gate (`privacy`)**: Blocks `navigator.sendBeacon` and third-party tracking SDKs anywhere outside explicitly permitted `allowedTelemetryPaths`.
4. **Supply-Chain Hardening (`supply-chain`)**: Flags `preinstall`, `install`, and `postinstall` hooks in `package.json` as well as unverified runtime `unpkg`/`jsdelivr`/plain-HTTP code downloads.
5. **GitHub Actions Security (`actions`)**: Detects untrusted `${{ github.event.* }}` / `${{ github.head_ref }}` interpolation in `run:` scripts, `permissions: write-all`, and untrusted checkouts in privileged `pull_request_target`, `workflow_run`, or `issue_comment` workflows.

## Comparison

| Capability | `npm audit` | GitHub CodeQL CLI | `eslint-plugin-security` | `lite-audit` |
| :--- | :--- | :--- | :--- | :--- |
| **Scans First-Party Code** | No (deps only) | Yes | Partial | **Yes (TS/JS/JSX/EJS AST)** |
| **Install Footprint** | Built-in | ~500 MB binary | ~15 MB | **~1.4 MB pure JS** |
| **400-File Monorepo Scan** | N/A | 2 to 5 minutes | 4 to 10 seconds | **< 400ms** |
| **In-Memory PR Audit (`--pr`)** | No | No | No | **Yes** |
| **Secrets, Privacy & Actions YAML** | No | Separate tools | No | **Built-in** |
| **Output Formats** | JSON | SARIF | ESLint | **Terminal, JSON & SARIF 2.1.0** |
