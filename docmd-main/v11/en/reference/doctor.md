---
title: "Doctor & Security Audit"
description: "Run docmd doctor to inspect configs, broken links, heading anchors, engines, plugins, and static security using lite-audit."
type: reference
---

`docmd doctor` is a built-in, workspace-aware diagnostic and static security auditor powered by [`lite-audit`](/lite-audit/). Run it locally or in CI to catch broken links, invalid config keys, missing assets, secret leaks, and unsafe HTML patterns before deploying.

![Doctor diagnostics and static security scan illustration](/assets/images/docs/doctor-security-audit.webp){.size-large .align-centre}

## Running doctor

```bash
# Run full diagnostics across your site or workspace
npx @docmd/core doctor

# Auto-fix safe issues where supported
npx @docmd/core doctor --fix

# Output structured JSON for CI pipelines
npx @docmd/core doctor --json
```

When `docmd build` finishes, it appends a concise one-line doctor summary automatically whenever concerns exist (staying silent when checks pass cleanly).

## What doctor inspects

| Category | Checks performed |
| :--- | :--- |
| **Configuration & schema** | Validates `docmd.config.*` against `docmd.schema.json`, flags unknown or deprecated keys, and verifies workspace root/prefix rules. |
| **Links & heading anchors** | Checks every internal link, `#heading` fragment, and navigation entry across single sites and multi-project workspaces. |
| **Local assets & containers** | Verifies referenced images, `src` playground scripts, file-backed `diff` paths, and `public/` static entries exist on disk. |
| **Routes & orphans** | Detects duplicate output routes and unreferenced Markdown files. |
| **Engines & plugins** | Verifies active execution engine (`js`, `rust` native binary, or `python` >= 3.8), plugin descriptors, and icon/model caches. |
| **Security & privacy (`lite-audit`)** | Scans for leaked credentials/API keys, unsafe inline scripts or `javascript:` URLs, path traversal attempts, and unwanted telemetry leaks. |

## Running in CI pipelines

Pass `--strict` on `build` or run `doctor --json` in GitHub Actions to fail pull requests when broken links or security findings appear:

```yaml ".github/workflows/docs.yml"
- name: Build and audit documentation
  run: |
    npx @docmd/core build --strict
    npx @docmd/core doctor
```

## Related

::: grids
    ::: grid
        ::: tile "lite-audit Library" url:"/lite-audit/" icon:"shield-check" description:"Explore the standalone static security and privacy auditor behind docmd doctor." /:::
    :::
    ::: grid
        ::: tile "Security & HTML Policy" url:"../configuration/security.md" icon:"lock" description:"Configure HTML sanitisation, strict link checks, and security.allowEnv." /:::
    :::
:::
