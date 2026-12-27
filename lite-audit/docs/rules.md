---
title: "Built-in Rules"
description: "Complete catalogue of the 24 built-in CodeQL-aligned AST, secret, privacy, supply-chain, and GitHub Actions rules."
---

# Built-in Rules

`lite-audit` includes **24 built-in rules** organised into five packs: `codeql`, `secrets`, `privacy`, `supply-chain`, and `actions`.

## CodeQL-Aligned JS/TS/EJS AST Pack (`codeql`)

| Rule ID | Severity | CWE | What It Detects & How to Fix |
| :--- | :--- | :--- | :--- |
| `js/bad-tag-filter` | HIGH | CWE-116 | HTML comment regexes matching `-->` without `--!?>`, or `<script>`/`<style>` filters missing `/i` or closing tag attributes (`</script foo>`). |
| `js/incomplete-multi-character-sanitization` | HIGH | CWE-116 | Single-pass `.replace()` stripping of `<!--`, `<script`, `<[^>]+>`, `../`, or `on*=`, plus chained regex HTML `<script>`/`on*=` stripping even inside convergence loops. |
| `js/incomplete-sanitization` | HIGH | CWE-116 | Non-global `.replace('<', ...)` string calls (first match only) and quote backslash escapes (`\"`) missing backslash escaping (`\\`). |
| `js/double-escaping` | HIGH | CWE-116 | Unescaping `&amp;` before `&lt;`/`&gt;`/`&quot;` (decoding `&amp;lt;` into `<`) or escaping `&` after `<`/`>`. |
| `js/incomplete-html-attribute-sanitization` | MEDIUM | CWE-79 | Template expressions inside quoted HTML attributes (`attr="${x}"`) that escape `<`/`>` without escaping the attribute quote delimiter. |
| `js/incomplete-url-substring-sanitization` | HIGH | CWE-20 | `.includes('example.com')`, `.includes('https://example.com/path')`, `.indexOf()`, or unanchored `.startsWith()`/`.endsWith()` domain checks bypassable by attacker hostnames. |
| `js/path-injection` | HIGH | CWE-22 | HTTP request inputs (`req.url`, `req.params`, `req.query`, `req.path`) passed to Node.js `fs` sinks (`readFile`, `stat`, `realpath`, etc.) without an explicit `startsWith(root + path.sep)` barrier. |
| `js/shell-command-injection` | CRITICAL | CWE-78 | Dynamic command strings passed to `exec`/`execSync` or `spawn`/`execFile` with `shell: true` and unvalidated dynamic arguments. |
| `js/second-order-command-line-injection` | HIGH | CWE-88 | Dynamic arguments passed to `git` subcommands (`clone`, `fetch`, `checkout`, etc.) without a `"--"` separator or leading-`-` rejection. |
| `js/polynomial-redos` | HIGH | CWE-1333 | Nested overlapping quantifiers (`(a+)+`), unanchored leading whitespace `(^|\s+)`, separator-wildcard overlaps, and trailing repetitions (`/-+$/`, `/\/+$/`). |
| `js/code-injection` | CRITICAL | CWE-94 | `eval()`, `new Function()`, and string code passed to `setTimeout()` or `setInterval()`. |
| `js/xss-dom-sink` | HIGH | CWE-79 | Unescaped dynamic expressions written to `.innerHTML`, `.outerHTML`, `.insertAdjacentHTML()`, or `document.write()`. |
| `js/xss-through-dom` | HIGH | CWE-79 | DOM values (`.textContent`, `.value`, `getAttribute()`, `dataset`, `location.search`/`hash`) written back into HTML sinks unescaped. |
| `js/xss-through-exception` | HIGH | CWE-79 | Exception `.message` or `.stack` interpolated directly into DOM HTML sinks or HTTP HTML responses unescaped. |
| `js/reflected-xss` | HIGH | CWE-79 | HTTP `req.url`, `req.query`, or `searchParams` reflected directly into `res.end()`/`res.write()`/`res.send()` HTML responses. |
| `js/server-side-unvalidated-url-redirection` | MEDIUM | CWE-601 | Dynamic `Location` redirect headers without `//evil.com` protocol-relative or hostname allowlist validation. |
| `js/unvalidated-dynamic-method-call` | HIGH | CWE-470 | Dynamic `handlers[req.action]()` invocation without `Object.hasOwn()` guard against `Object.prototype` methods. |
| `js/prototype-pollution` | HIGH | CWE-1321 | Dynamic `target[key] = val` writes inside object merge/path loops without rejecting `__proto__`, `constructor`, and `prototype`. |
| `js/insecure-randomness` | MEDIUM | CWE-338 | `Math.random()` initialising nonces, tokens, secrets, salts, CSRF values, or session identifiers. |

## Secrets, Privacy, Supply-Chain & Actions Packs

| Rule ID | Pack | Severity | CWE | What It Detects & How to Fix |
| :--- | :--- | :--- | :--- | :--- |
| `js/hardcoded-credentials` | `secrets` | CRITICAL | CWE-798 | Hardcoded AWS keys (`AKIA...`), GitHub PATs (`ghp_...`, `github_pat_...`), OpenAI/Anthropic keys, npm tokens, Slack tokens, Google API keys, and PEM private keys. |
| `privacy/telemetry-beacon` | `privacy` | HIGH | CWE-359 | `navigator.sendBeacon` and third-party tracking endpoints (GA, GTM, Mixpanel, Segment, Amplitude, PostHog, Sentry, Clarity, Hotjar) outside `allowedTelemetryPaths`. |
| `supply-chain/postinstall-script` | `supply-chain` | CRITICAL | CWE-829 | `preinstall`, `install`, or `postinstall` lifecycle scripts in `package.json`. Ship prebuilt platform packages via `optionalDependencies` instead. |
| `supply-chain/unverified-remote-download` | `supply-chain` | HIGH | CWE-494 | Runtime `fetch()` or `http.get()` calls downloading from `unpkg.com`, `cdn.jsdelivr.net`, `esm.sh`, or non-localhost `http://` URLs. |
| `ci/workflow-security` | `actions` | CRITICAL | CWE-78 / CWE-829 | Untrusted `${{ github.event.* }}` / `${{ github.head_ref }}` interpolated in `run:` scripts, `permissions: write-all`, or untrusted checkouts inside privileged `pull_request_target`, `workflow_run`, or `issue_comment` workflows. |
