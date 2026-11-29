# Pi hygiene profile (proposal)

**Status: proposal, non-scoring, documentation only.** This document proposes
an optional profile for the [pi coding agent](https://pi.dev) configuration
surface, modeled on the existing
[Copilot hygiene profile](COPILOT-HYGIENE.md). It adds no stable rules, no
score changes, and no gates. The stable 49-rule, six-dimension scoring model
remains unchanged.

## Motivation

A live scan of a production pi setup scored 83/100 with 39 discovery
limitations: CATES sees `AGENTS.md` and `mcp.json` but none of pi's own
configuration surfaces. The largest always-loaded cost in a pi setup is not
instructions — it is **extensions, which load at process boot and are
invisible to the current scan**.

Measured on the scanned setup (2026-11-29, openai-cl100k):

| Surface | Scope | Tokens today |
|---|---|---|
| `AGENTS.md` | always-loaded | 1,161 (after remediation; was 2,748, TE001) |
| extensions `*.ts` | **always-loaded at boot** | not assessed |
| `skills/*/SKILL.md` | on-demand | not assessed |
| `settings.json` (packages, compaction, tools) | conditional | not assessed |
| `mcp.json` | conditional | 1,553 (assessed) |

## Candidate checks (experimental, non-scoring)

| ID | Check | Rationale |
|---|---|---|
| `PIE001` | always-loaded extension count and size budget | every extension is paid at every session boot; no hot-reload |
| `PIE002` | silent `catch {}` in extension hook handlers | guard failures invisible for weeks unless logged to an audit surface |
| `PIE003` | skill YAML frontmatter validity | invalid frontmatter causes client startup warnings |
| `PIS001` | `settings.json` `packages` version pinning | same supply-chain rule as MCP servers; pinning is not provenance (see MA06) |
| `PIS002` | `defaultThinkingLevel`/compaction thresholds present | output-cost economics depend on them; missing values are silent defaults |
| `PIM001` | `mcp.json` servers: pinned versions, disabled-server retention | extends the existing MCP checks with pi's disabled/enable lifecycle |

## Discovery gaps observed (assessed-not-covered surfaces)

`settings.json`, `extensions/*.ts`, `skills/*/SKILL.md`, `prompts/`,
`agent-discipline.md`, and npm `packages` were reported as
`NOT ASSESSED [max-depth]`/`NOT ASSESSED [symlink]` — 39 limitations on one
setup. A pi profile would add file-type discovery for these surfaces, with
the same "not assessed ≠ passing" honesty rule the Copilot profile uses.

## Out of scope

Runtime enforcement, always-loaded budgets beyond the existing TE rules, and
any claim that a scan grade establishes runtime behavior (per
[Modern Agent Assurance](MODERN-AGENT-ASSURANCE.md)).
