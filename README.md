# brandprint

Local **Python** CLI + **MCP** server that extracts a full design system from a live website into AI-readable `DESIGN.md` (and related files) for Cursor, Claude Code, Codex, Antigravity — and for humans reading Markdown.

> **Status:** Spec approved · implementation plan next  
> Spec: [`docs/AGENT-SPEC.md`](docs/AGENT-SPEC.md)

## Idea

```text
“წამოიღე დიზაინ სისტემა https://example.com-დან”
        → brandprint MCP / CLI
        → Playwright getComputedStyle
        → design-system/DESIGN.md (+ tokens, manifest)
        → coding agent builds UI from that package
```

## Approach

**Hybrid (C):** Python owns CLI, MCP, package layout, and lint. Deterministic browser extraction runs in-process (Playwright). Optional LLM only for prose enrichment — core path needs **no API key**.

## Docs

- [`docs/AGENT-SPEC.md`](docs/AGENT-SPEC.md) — product & format
- [`docs/superpowers/plans/`](docs/superpowers/plans/) — implementation plans (when present)
