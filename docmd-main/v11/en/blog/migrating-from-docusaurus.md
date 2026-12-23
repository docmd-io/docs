---
title: "Migrating a Docusaurus site to docmd in under 10 minutes"
description: "Walk through converting an existing Docusaurus repository with docmd migrate --docusaurus, preserving admonitions and MDX, and verifying links with docmd doctor."
layout: article
date: "2026-12-08"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["Migration", "Docusaurus"]
cover: "/assets/images/blog/migrating-from-docusaurus.webp"
backLabel: "Back to Blog"
---

Docusaurus is a capable React-based documentation framework, yet many engineering teams find themselves spending more time upgrading Webpack, React, and hundreds of megabytes of `node_modules` than writing documentation. Moving a Markdown-heavy Docusaurus repository to `docmd` takes one CLI command and keeps your prose, admonitions, and common JSX tags working.

## Step 1: Preview the migration with dry run

Inside your existing Docusaurus repository, inspect what `docmd migrate` will generate without touching any files:

```bash
npx @docmd/core migrate --docusaurus --dry-run
```

When the plan looks right, run the conversion:

```bash
npx @docmd/core migrate --docusaurus
```

`docmd` parses `docusaurus.config.*` and `sidebars.*` to generate a clean `docmd.config.json` and `navigation.json`, maps your `docs/` hierarchy, and leaves your existing Docusaurus files intact until you verify the new site.

## Step 2: What works without rewriting Markdown

Two built-in compatibility layers eliminate most manual search-and-replace work:

- **Admonition aliases**: Docusaurus blocks (`:::note`, `:::tip`, `:::info`, `:::caution`, `:::danger`) compile natively to `docmd` callouts with zero edits.
- **Built-in MDX mappings (`@docmd/plugin-mdx`)**: Standard `<Tabs>`, `<Tab>`, `<Callout>`, `<Card>`, `<Cards>`, and `<Steps>` components compile at build time via `lite-mdx` with zero client React bundle.

For Docusaurus `<Tabs>` that only wrap fenced code blocks, consider switching them over time to `::: code-group` for synced cross-page tab selection with cleaner plain Markdown.

## Step 3: Preview and audit before cutting over

Start the local preview server and run a strict build plus workspace audit:

```bash
npx @docmd/core dev
npx @docmd/core build --strict && npx @docmd/core doctor
```

`docmd doctor` flags any remaining Docusaurus-only React imports, broken relative links, or missing static images so you can fix them in minutes.

## Step 4: Drop the old dependencies and deploy

Once `docmd doctor` reports zero concerns, remove `@docusaurus/*`, `react`, and `react-dom` from `package.json` (keeping `@docmd/core` in `devDependencies`), generate a deployment workflow with `npx @docmd/core deploy --github-pages` (or `--cloudflare`, `--vercel`, `--netlify`), and push.

## Further reading

- [Migration Guide (All 20 Platforms)](../migration/index.md)
- [MDX Components Reference](../content/mdx.md)
- [Comparison Fact-Sheet](../comparison.md)
