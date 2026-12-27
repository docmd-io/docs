---
title: "Agent Skills"
description: "Load official docmd Agent Skills and launch Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, Windsurf, or Antigravity in one command."
type: guide
---

Install official `docmd` **Agent Skills** (`SKILL.md` instruction packs) and launch your AI coding agent in one command using `npx docmd-skills` (works standalone, even before installing `@docmd/core`) or `npx @docmd/core`.

![MCP and Agent Skills workflow illustration](/assets/images/blog/mcp-and-agent-skills.webp){.size-large .align-centre}

## Launch an agent in one command

Run `npx docmd-skills` with your agent's flag to install `docmd` skills directly into that agent's directory and launch it immediately:

```bash
# Install docmd skills and launch your coding agent
npx docmd-skills --claude

# Launch with your own starting task
npx docmd-skills --claude "Set up docmd docs for this repository"

# Launch a clean blank session with no kickoff prompt
npx docmd-skills --claude --raw
```

Predefined agent flags (works with both `npx docmd-skills` and `npx @docmd/core`):

```text
--claude | --codex | --gemini | --opencode | --cursor | --copilot | --windsurf | --antigravity
```

| Flag | Agent | Target skills directory | Behaviour |
| :--- | :--- | :--- | :--- |
| `--claude` | Claude Code | `.claude/skills` | Installs skills and launches `claude` |
| `--codex` | OpenAI Codex CLI | `.agents/skills` | Installs skills and launches `codex` |
| `--gemini` | Gemini CLI | `.gemini/skills` | Installs skills and launches `gemini` |
| `--opencode` | OpenCode | `.agents/skills` | Installs skills and launches `opencode` |
| `--copilot` | GitHub Copilot | `.github/skills` | Installs skills and launches `copilot` |
| `--cursor` | Cursor | `.cursor/skills` | Installs skills ready for Cursor |
| `--windsurf` | Windsurf | `.windsurf/skills` | Installs skills ready for Windsurf |
| `--antigravity` | Antigravity | `.agents/skills` | Installs skills ready for Antigravity |

Pass `--no-launch` (or `--install-only`) alongside any terminal agent flag to install skills without launching the CLI.

## Using another AI agent

If your coding agent is not listed above, `docmd-skills` follows the open **Agent Skills** standard (`.agents/skills`) and supports any custom directory:

```bash
# Auto-detect existing agent folders or install to .agents/skills
npx docmd-skills

# Install into any custom agent skills directory
npx docmd-skills ./path/to/your-agent/skills

# Install globally across all repositories
npx docmd-skills install --global
```

You can also connect any MCP-compatible IDE directly to live `docmd` skills and docs via `npx @docmd/core mcp` (`docmd://skills/*`).

## Included skill packs

| Pack | Flag / filter | Purpose |
| :--- | :--- | :--- |
| **`docmd-skills`** *(default)* | `user` / `site` | Installing `docmd`, authoring `docmd.config.json`, layouts, containers (`/:::`), Cloud Relay, workspaces, and deployments |
| **`docmd-writer`** *(default)* | `writer` | Documentation structure, clear prose, TOC hierarchy, and AI-readable writing patterns |
| **`docmd-dev`** | `--dev` / `dev` | Extending `docmd` with custom plugins (`definePlugin`), templates (`defineTemplate`), and engine tasks |

## Commands and flags

| Command | Description |
| :--- | :--- |
| `npx docmd-skills --<agent> [prompt]` | Install skills for that agent and launch it (with an optional starting task) |
| `npx docmd-skills --<agent> --raw` | Install skills and open a blank interactive session |
| `npx docmd-skills --<agent> --no-launch` | Install skills for that agent without launching its CLI |
| `npx docmd-skills install [dir]` | Auto-detect local agent directories or install into `[dir]` |
| `npx docmd-skills install --global` | Install into global home agent directories (`~/.claude`, `~/.agents`, etc.) |
| `npx docmd-skills install --all` | Install all three packs (`docmd-skills`, `docmd-writer`, `docmd-dev`) |
| `npx docmd-skills status` | Show detected agent directories and installed skill versions |
| `npx docmd-skills remove [dir]` | Remove installed `docmd` skill directories cleanly |

All commands above also work through `npx @docmd/core skills ...` or top-level shorthand `npx @docmd/core --claude` / `--codex` / `--gemini`.

## Related

::: grids
    ::: grid
        ::: tile "MCP Server" url:"./mcp-server.md" icon:"terminal" description:"Pair Agent Skills with docmd mcp so IDEs can query and validate live docs." /:::
    :::
    ::: grid
        ::: tile "MCP & Agent Skills Blog Guide" url:"../blog/mcp-and-agent-skills.md" icon:"newspaper" description:"Practical workflow connecting Cursor and Claude to your docs repo." /:::
    :::
:::
