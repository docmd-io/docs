---
title: "Contributing & Local Setup"
description: "Set up local development for docmd and the docs.docmd.io workspace, run quality gates, and sync translations."
type: guide
---

Set up a local clone of `docmd` or `docmd-io/docs` to contribute framework features, templates, plugins, or documentation updates.

## Prerequisites

- **Node.js**: v20 or newer (v22 LTS recommended)
- **pnpm**: v10 or newer

## Developing the documentation site

```bash
git clone https://github.com/docmd-io/docs.git
cd docs
pnpm install
npx @docmd/core dev
```

Your local workspace opens at `http://127.0.0.1:3000`. Pass `--no-open` (or set `DOCMD_NO_OPEN=true`) in headless or remote environments.

## Developing the docmd monorepo

```bash
git clone https://github.com/docmd-io/docmd.git
cd docmd
pnpm install
pnpm build
pnpm prep
```

`pnpm prep` runs the full release gate: ESLint (zero warnings), `lite-audit` static security checks, CVE checks, all unit/integration test suites, and consumer tarball verification.

## Verification and translations workflow

1. Update the canonical English source files in `docmd-main/v11/en/` using British English prose.
2. Run `npx @docmd/core build && npx @docmd/core doctor` to confirm zero broken links or audit concerns.
3. Mirror structural and prose updates to `de/`, `es/`, and `zh/` while keeping frontmatter keys, container markers, and code snippet titles intact.

## Related

::: grids
    ::: grid
        ::: tile "Contributing Guide on GitHub" url:"external:https://github.com/docmd-io/docmd?tab=contributing-ov-file" icon:"github" description:"Read PR guidelines, commit conventions, and release procedures." /:::
    :::
    ::: grid
        ::: tile "Plugin SDK" url:"./plugins.md" icon:"puzzle" description:"Build and test custom docmd plugins locally." /:::
    :::
:::
