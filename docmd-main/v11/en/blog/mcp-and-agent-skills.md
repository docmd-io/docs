---
title: "Wiring your docs into Cursor and Claude with MCP and Agent Skills"
description: "Combine docmd mcp and docmd skills so coding agents search live documentation, verify links, and author accurate v0.11 Markdown without hallucinations."
layout: article
date: "2026-12-18"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "MCP", "Skills"]
cover: "/assets/images/blog/mcp-and-agent-skills.webp"
backLabel: "Back to Blog"
---

AI coding agents struggle with documentation repositories for two distinct reasons: they guess outdated config syntax from training memory, and they grep blindly across dozens of Markdown files without understanding routes or navigation. Pairing **`docmd skills`** with **`docmd mcp`** fixes both problems locally with zero external services.

## Step 1: Install version-matched Agent Skills

Run `docmd skills install` inside your repository to write curated `SKILL.md` instruction packs directly into your agent's skills directory (`.cursor/skills`, `.claude/skills`, `.agents/skills`, `.github/skills`, `.gemini/skills`, or `.windsurf/skills`):

```bash
# Install the core site-authoring pack
npx @docmd/core skills install

# Or install site authoring, technical writing, and plugin/template dev packs together
npx @docmd/core skills install --all
```

Whenever you upgrade `@docmd/core`, run `npx @docmd/core skills update` so your agent instructions always match the exact config schema, container syntax (`/:::`), and CLI flags you have installed.

## Step 2: Connect the local stdio MCP server

While Agent Skills teach your assistant *how* `docmd` works, the built-in Model Context Protocol server (`docmd mcp`) gives your IDE live, read-and-validate tools over your actual documentation workspace.

Add `docmd` to Cursor, Claude Desktop, or Windsurf MCP settings:

```json "mcp.json"
{
  "mcpServers": {
    "docmd": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your-docs-repo"
    }
  }
}
```

Your assistant can now query your workspace's search index, inspect navigation trees, read specific pages with frontmatter intact, and validate broken links before committing edits.

## What changes in day-to-day authoring

With both connected:

- Asking *"Add a new API endpoint page using reference layout and a POST badge"* produces valid `docmd.config.json`, `navigation.json`, and canonical `/:::` container syntax on the first pass.
- Asking *"Check if any internal links broke after renaming this section"* runs structured validation directly over your workspace graph instead of fragile regex sweeps.
- Everything runs locally over stdio with zero network exposure.

## Further reading

- [Agent Skills Reference](../reference/skills.md)
- [MCP Server Reference](../reference/mcp-server.md)
- [Doctor & Security Audit](../reference/doctor.md)
