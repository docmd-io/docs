---
title: "Agent Skills"
description: "Install and sync official docmd Agent Skills into Cursor, Claude Code, GitHub Copilot, Antigravity, and Windsurf with docmd skills."
type: reference
---

`docmd skills` (powered by `@docmd/skills`) installs curated, version-matched **Agent Skills** (`SKILL.md` instruction packs) directly into your repository or user home directory so coding agents author accurate `docmd` v0.11 configs, containers, plugins, and templates without hallucinating outdated syntax.

![MCP and Agent Skills workflow illustration](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## Quick install

```bash
# Auto-detect your IDE skills folder and install the core site-authoring pack
npx @docmd/core skills install

# Install globally across all your projects
npx @docmd/core skills install --global

# Install all packs (site authoring, technical writing, and framework dev)
npx @docmd/core skills install --all
```

Standalone `npx docmd-skills` (`v2.0.0+`) delegates directly to `@docmd/skills` with identical subcommands and flags.

## Included skill packs

| Pack | Flag / filter | Purpose |
| :--- | :--- | :--- |
| **`docmd-skills`** *(default)* | `user` / `site` | Authoring `docmd.config.json`, layouts, containers (`/:::`), Cloud Relay, workspaces, and deployments |
| **`docmd-writer`** | `writer` | Technical documentation structure, British English voice, TOC hierarchy, and AI-readable writing patterns |
| **`docmd-dev`** | `--dev` / `dev` | Extending `docmd` with custom plugins (`definePlugin`), templates (`defineTemplate`), and engine tasks |

## Auto-detected agent directories

When you omit `--target`, `docmd skills install` detects existing agent folders automatically:

- `.agents/skills`
- `.claude/skills`
- `.cursor/skills`
- `.github/skills`
- `.gemini/skills`
- `.windsurf/skills`

Override the destination explicitly with `--target <path>` (aliases `-t`, `--dir`).

## Subcommands and flags

| Command | Description |
| :--- | :--- |
| `docmd skills install [dir]` | Install selected skill packs into the detected or specified directory |
| `docmd skills update` / `sync` | Refresh installed skills to match your active `@docmd/core` version |
| `docmd skills status` | Report which skill packs and versions are currently installed |
| `docmd skills remove` / `uninstall` | Remove installed `docmd` skill directories cleanly |

## Related

::: grids
    ::: grid
        ::: tile "MCP Server" url:"./mcp-server.md" icon:"terminal" description:"Pair Agent Skills with docmd mcp so IDEs can query and validate live docs." /:::
    :::
    ::: grid
        ::: tile "MCP & Agent Skills Blog Guide" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"Practical workflow connecting Cursor and Claude to your docs repo." /:::
    :::
:::
