---
title: "Why AI agents need a knowledge graph, not just a sitemap"
description: "How to structure typed concepts, descriptive metadata, and cross-links so your Open Knowledge Format (OKF) bundle and llms.txt complement each other."
layout: article
date: "2026-12-12"
author:
  name: "docmd Team"
  role: "Engineering"
tags: ["AI", "OKF"]
cover: "/assets/images/blog/okf-knowledge-bundles.webp"
backLabel: "Back to Blog"
---

[`@docmd/plugin-okf`](../plugins/okf.md) compiles an [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) (OKF) bundle alongside every build. Where [`llms.txt`](../plugins/llms.md) hands an AI model a flat list of pages, OKF structures your site as a typed wiki graph that agents can traverse selectively.

## A wiki graph, not a folder tree

Human readers usually browse a documentation tree top-down through a sidebar. Coding agents navigate horizontally, jumping from an API endpoint to its authentication model, error codes, and deployment constraints.

OKF keeps that contract minimal:

1. **One required field**: every concept declares a `type` (`api`, `guide`, `reference`, `runbook`, `concept`).
2. **Producer and consumer independence**: any build tool can emit OKF, and any agent, search engine, or visualiser can read it.
3. **Format, not platform**: plain YAML and Markdown files inside `site/okf/`, tied to zero proprietary services.

## Anatomy of a generated bundle

::: filetree "site/okf/"
okf/
  **okf.yaml** # Typed concept manifest with tags, paths, and descriptions
  index.md # Grouped catalogue by concept type
  concepts/
    api-authentication.md
    multi-project-workspaces.md
  graph/ # Emitted when plugins.okf.graph is true
    index.html
    graph.json
  _meta/
    bundle.json
    lint-report.txt
:::

## Assigning meaningful concept types

`@docmd/plugin-okf` infers `type` from URL prefixes (`/api/` -> `api`, `/reference/` -> `reference`, `/guides/` -> `guide`), and you can override it explicitly in frontmatter:

```yaml
---
type: api
title: "Authentication API"
description: "OAuth 2.0 and JWT token verification flow for the Projects API."
tags: ["auth", "security"]
---
```

When every page declares a clear `type` and plain-English `description`, an agent scanning `okf.yaml` knows immediately which file holds a runnable API spec versus a conceptual overview.

## Cross-links build the graph

Relationships in `graph.json` come directly from your internal Markdown links. Link forward when introducing a dependency (for example [MCP & Agent Skills](./mcp-and-agent-skills.md)) and link back from companion guides (such as [Adding an AI Assistant](./ai-assistant-setup.md)). Avoid linking every repeated noun; meaningful edges keep the graph crisp.

## When to use OKF alongside flat AI context

- **Flat context (`llms.txt`)**: best when an agent needs everything at once on sites under ~50 pages.
- **Typed graph (`okf/okf.yaml`)**: best on larger sites where loading every page wastes context window tokens; the agent reads the manifest first and fetches only the concepts it needs.

To exclude an individual page from OKF while keeping it in search, set `okf: false` in frontmatter. Use `noindex: true` to exclude a page from every downstream consumer (search, sitemap, `llms.txt`, and OKF).

## Four mistakes to avoid

### Skipping explicit concept types

If 80% of your manifest defaults to `concept`, agents cannot distinguish guides from API references. Add `type` frontmatter consistently across sections.

### Leaving orphan pages with zero inbound links

An unlinked page appears as an isolated node in `graph.json`. Reference it from at least one parent overview or **Related** section.

### Writing cryptic descriptions

Write plain-English descriptions (*"Weekly active users computed from the event stream"*) rather than internal acronyms (*"WAU (ms)"*).

### Skipping the lint report

Inspect `site/okf/_meta/lint-report.txt` after `docmd build` to spot untyped concepts, broken links, and isolated nodes before shipping.

## Further reading

- [OKF Bundle Plugin Reference](../plugins/okf.md)
- [LLMs Plugin Reference](../plugins/llms.md)
- [AI Assistant Setup with Cloud Relay](./ai-assistant-setup.md)
