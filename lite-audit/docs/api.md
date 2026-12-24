---
title: "Programmatic API"
description: "Embed lite-audit directly into build tools, diagnostic runners, custom linters, and PR automation."
---

# Programmatic API

Every analyzer, diff patcher, rule helper, and output formatter in `lite-audit` is exported as a typed ES module so you can embed security and privacy scanning directly into your own CLI tools and CI scripts.

## `auditProject(options?: AuditOptions): Promise<AuditReport>`

Runs a full directory scan, git diff scan (`changed`, `staged`, `diff`), or GitHub PR scan (`pr`) and returns a structured `AuditReport`.

```ts
import { auditProject, formatTerminal, formatSarif } from 'lite-audit';

const report = await auditProject({
  cwd: process.cwd(),
  include: ['packages', 'tools', 'tests'],
  allowedTelemetryPaths: ['packages/plugins/analytics/'],
  safeHtmlHelpers: ['sanitizeCustomHtml'],
  minSeverity: 'LOW',
  failOnSeverity: 'MEDIUM',
});

if (!report.ok) {
  console.error(formatTerminal(report, { skipHeader: true }));
  process.exit(report.exitCode);
}
```

### `AuditReport` Shape

```ts
export interface AuditReport {
  ok: boolean;
  exitCode: number; // 0 when passing, 1 when findings >= failOnSeverity exist
  mode: 'full' | 'changed' | 'staged' | 'diff' | 'pr';
  scope: string;
  cwd: string;
  filesScanned: number;
  rulesChecked: number;
  elapsedMs: number;
  summary: {
    total: number;
    critical: number;
    high: number;
    medium: number;
    low: number;
    inDiff: number;
    byPack: Record<string, number>;
    byRule: Record<string, number>;
  };
  findings: AuditFinding[];
}
```

## Direct In-Memory String Analyzers

Use the low-level synchronous analyzers when scanning virtual files, editor buffers, or custom compiler outputs without touching disk:

- **`auditSourceText(code, filePath?, options?)`**: Parses JS, TS, JSX, TSX, MJS, CJS, or `.ejs` source strings and returns `AuditFinding[]`.
- **`auditPackageJsonText(jsonText, filePath?, options?)`**: Checks `package.json` content for install lifecycle hooks (`preinstall`, `install`, `postinstall`).
- **`auditWorkflowText(yamlText, filePath?, options?)`**: Checks GitHub Actions YAML workflows for expression injection, `write-all` permissions, and untrusted checkouts inside privileged `pull_request_target`, `workflow_run`, or `issue_comment` workflows.

```ts
import { auditSourceText } from 'lite-audit';

const findings = auditSourceText(
  `const out = html.replace(/&amp;/g, '&').replace(/&lt;/g, '<');`,
  'src/entities.ts'
);
```

## Unified Diff & PR Auditing (`auditDiff` & `auditGitHubPR`)

```ts
import { auditDiff, auditGitHubPR } from 'lite-audit';

// Audit any unified git diff string against local base files in memory
const diffReport = await auditDiff(gitDiffOutput, {
  cwd: process.cwd(),
  badge: 'COMMIT',
});

// Fetch via `gh pr diff` and audit a remote GitHub Pull Request
const prReport = await auditGitHubPR(329, {
  cwd: process.cwd(),
  repo: 'docmd-io/docmd',
});
```

## Configuration Files & Custom Rules (`defineConfig` & `defineRule`)

`lite-audit` automatically discovers `lite-audit.config.mjs`, `lite-audit.config.js`, `lite-audit.config.json`, or a `"liteAudit"` field in `package.json`.

Use `defineRule()` to author project-specific regex rules or custom Babel/ESTree AST rules:

```js
// lite-audit.config.mjs
import { defineConfig, defineRule } from 'lite-audit';

const rawEjsRule = defineRule({
  id: 'custom/raw-ejs-output',
  name: 'Raw unescaped EJS output (<%-)',
  severity: 'MEDIUM',
  cwe: 'CWE-79',
  include: ['.ejs'],
  exclude: ['layout.ejs'],
  pattern: /<%-/g,
  filter: ({ line }) => !line.includes('escapeHtml(') && !line.includes('include('),
  fix: 'Use `<%=` escaped output or explicitly escape dynamic strings.',
});

const forbidEvalAlias = defineRule({
  id: 'custom/no-debugger',
  name: 'Debugger statement in source',
  severity: 'LOW',
  fix: 'Remove debugger statements before committing.',
  check: ({ ast }) => {
    const matches = [];
    for (const stmt of ast?.program?.body || []) {
      if (stmt.type === 'DebuggerStatement') {
        matches.push({ line: stmt.loc.start.line });
      }
    }
    return matches;
  },
});

export default defineConfig({
  include: ['packages', 'tools', 'tests'],
  allowedTelemetryPaths: ['packages/plugins/analytics/'],
  customRules: [rawEjsRule, forbidEvalAlias],
});
```
