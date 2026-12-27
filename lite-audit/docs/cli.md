---
title: "CLI & CI Pipelines"
description: "Command-line flags, git diff and GitHub PR modes, SARIF 2.1.0 output, and CI workflow integration."
---

# CLI & CI Pipelines

`lite-audit` ships a standalone binary designed for local terminal workflows, pre-commit hooks, monorepo diagnostic runners, and CI/CD pipelines.

## Scan Modes

### Full Repository Scan
Scans all source files, EJS templates, `package.json` manifests, and `.github/workflows/*.yml` files. Any finding sitting on an uncommitted or unpushed git diff line is automatically badged with `[IN LOCAL COMMIT/DIFF]`.

```bash
npx lite-audit
npx lite-audit ./packages --include src,scripts
```

### Commit, Staged & Branch Diff Modes
Focus exclusively on modified files and hunks for fast pre-commit and pull-request checks:

```bash
# Pre-commit hook: staged git index changes only
npx lite-audit --staged

# Working tree + unpushed local commits
npx lite-audit --changed

# Compare against a specific branch or commit ref
npx lite-audit --diff origin/main
npx lite-audit --diff HEAD~1
```

### In-Memory GitHub PR Auditing (`--pr`)
Audit any open or closed GitHub Pull Request directly from your terminal using `gh pr diff`. `lite-audit` patches unified diff hunks against base files **in memory** so full-file AST context (`imports`, `do...while` loops, variable declarations) is preserved without checking out untrusted fork code onto your machine.

```bash
# Audit PR #329 in the current repository
npx lite-audit --pr 329

# Audit PR #42 in any remote GitHub repository
npx lite-audit --pr 42 --repo docmd-io/docmd
```

## CLI Flags Reference

| Flag | Description |
| :--- | :--- |
| `[dir]` | Root directory to scan (defaults to `process.cwd()`). |
| `--changed` | Scan uncommitted working tree edits and unpushed local commits. |
| `--staged` | Scan staged git changes (`git diff --cached`). |
| `--diff [ref]` | Scan changes relative to `<ref>` (for example `origin/main`). |
| `--pr <number>` | Audit a GitHub Pull Request in-memory via `gh pr diff`. |
| `--repo <owner/repo>` | Target a remote GitHub repository with `--pr`. |
| `--config <path>` | Load a specific `lite-audit.config.{json,mjs,js}` file. |
| `--no-config` | Ignore config files. |
| `--include <paths>` | Comma-separated subdirectories or files to scan. |
| `--pack <packs>` | Comma-separated packs: `codeql,secrets,privacy,supply-chain,actions`. |
| `--ignore-rule <ids>` | Comma-separated rule IDs to disable. |
| `--severity <level>` | Minimum reported severity: `low`, `medium`, `high`, `critical`. |
| `--fail-on <level>` | Minimum severity that exits with status `1` (default: `low`). |
| `--json` | Emit structured JSON report. |
| `--sarif` | Emit OASIS SARIF 2.1.0 report for GitHub Code Scanning. |
| `--list-rules` | List all built-in rules with CWE IDs and exit. |
| `--skip-header` | Compact TUI mode without outer header frame. |
| `--quiet`, `-q` | Emit nothing on stdout when zero findings are detected. |
| `--no-color` | Disable ANSI colours. |

## GitHub Actions & Code Scanning (SARIF 2.1.0)

`lite-audit --sarif` emits valid OASIS SARIF 2.1.0 reports containing CWE tags and CVSS `security-severity` metadata compatible with `github/codeql-action/upload-sarif`:

```yaml
name: Security Audit
on: [push, pull_request]

permissions:
  contents: read
  security-events: write

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - name: Run lite-audit
        run: npx lite-audit --sarif > lite-audit.sarif
      - name: Upload SARIF to GitHub Security
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: lite-audit.sarif
```

## Inline Suppressions

Suppress false positives on the current line or next line globally or for specific rule IDs:

```ts
// lite-audit-ignore js/xss-dom-sink : static allowlisted SVG markup
iconEl.innerHTML = STATIC_ICONS[name];
```

`// audit-ignore`, `// codeql-ignore`, `// lgtm[...]`, `// eslint-disable-next-line`, and `// eslint-disable-line` are also recognised automatically.
