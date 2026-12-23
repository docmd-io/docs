---
title: "How to add llms.txt, OKF bundles, and an MCP server to your documentation"
description: "Why standard HTML documentation fails AI assistants and how docmd automatically generates llms.txt, llms-full.txt, Open Knowledge Format graphs, and a local MCP server."
layout: article
date: "2026-12-23"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "llms.txt", "MCP", "OKF"]
cover: "/assets/images/blog/add-llms-txt-to-documentation.webp"
backLabel: "Back to Blog"
---

Developers increasingly discover and learn tools through Cursor, Claude Code, ChatGPT, and Perplexity before they ever click a sidebar link. When an AI crawler or coding agent fetches a standard SPA documentation site, it often hits JavaScript shells, navigation boilerplate, and fragmented HTML instead of clean technical prose.

Three open formats solve this problem cleanly at different layers: **`llms.txt`** for web discovery, **Open Knowledge Format (OKF)** for structured concept graphs, and **MCP (Model Context Protocol)** for live IDE querying. `docmd` ships all three built in with zero extra plugins.

## 1. Automatic `llms.txt`, `llms-full.txt`, and `llms.json`

Every `docmd build` runs `@docmd/plugin-llms` automatically and writes three machine-readable files at your site root:

- `/llms.txt`: concise Markdown index listing every page title, description, and canonical URL.
- `/llms-full.txt`: complete single-file Markdown corpus for pasting or streaming into long-context LLMs.
- `/llms.json`: typed JSON manifest for automated ingestion pipelines.

Add your canonical `url` in `docmd.config.json` so emitted links are absolute:

```json "docmd.config.json"
{
  "title": "My Library Docs",
  "url": "https://docs.example.com"
}
```

`docmd` also injects `<link rel="alternate">` discovery tags into page `<head>` headers automatically.

## 2. Open Knowledge Format (`okf/`) bundles

`llms-full.txt` works well for small sites, yet multi-version or 500-page documentation repositories exceed practical prompt budgets. `@docmd/plugin-okf` (also enabled by default) compiles your documentation into a structured `site/okf/` knowledge bundle containing `okf.yaml` metadata, typed concept files, and explicit cross-page relationships so RAG pipelines retrieve only the exact concepts needed.

## 3. Live local IDE queries with `docmd mcp`

When contributors or users work inside Cursor, Claude Desktop, or Claude Code, they can query your local documentation directly over `stdio` JSON-RPC 2.0 without copying files:

```json "claude_desktop_config.json"
{
  "mcpServers": {
    "my-docs": {
      "command": "npx",
      "args": ["@docmd/core", "mcp"],
      "cwd": "/path/to/your/docs"
    }
  }
}
```

The built-in MCP server exposes six sandboxed tools (`search_docs`, `list_docs`, `read_doc`, `get_config`, `validate_docs`, and `get_llms_context`) and suppresses terminal banners on `stdout` so JSON-RPC streams parse cleanly.

## 4. Writing documentation that AI agents retrieve accurately

Generating the files is half the work; prose structure determines whether agents cite the right answer:

- **Lead with the direct answer:** Put the concrete definition, requirement, and primary command in the first two sentences under each page title or `H2`.
- **Keep headings plain and descriptive:** Avoid putting code fences or cryptic jargon inside headings (`H2` and `H3` form both human TOCs and RAG chunk labels).
- **State defaults and constraints explicitly:** Specify exact defaults (`Node.js 20+`, `false` by default, `MIT licence`) rather than vague qualifiers.
- **Pair with Agent Skills:** Run `npx @docmd/core skills install` to drop version-matched `SKILL.md` instructions directly into your IDE folder.

## Related references

- [LLM Context Plugin (`llms.txt`)](../plugins/llms.md)
- [OKF Bundle Plugin](../plugins/okf.md)
- [MCP Server Reference](../reference/mcp-server.md)
- [Agent Skills](../reference/skills.md)
