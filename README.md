# brandprint

Local **design memory** for coding agents: extract a website’s design system into AI-readable `DESIGN.md` (plus tokens/manifest) so Cursor, Claude Code, Codex, and similar tools can build UI **from that Package** — not from vibes.

> **Status:** Architecture locked · docs ready · implementation next  
> Not a website. Not a UI builder. Install into your IDE agent.

## What it is / is not

| Is | Is not |
|----|--------|
| Playwright-based extract → on-disk Package | Hosted SaaS / gallery site |
| CLI + Agent Skill + MCP on one Python kernel | Required paid LLM API for core extract |
| Memory layer Consumers read to stay on-brand | The thing that implements your landing page |

**Hybrid C:** deterministic capture + clustering; optional LLM only for prose enrichment.

```text
“Use https://example.com’s design system”
        → Skill / MCP / CLI
        → Playwright getComputedStyle
        → design-system/DESIGN.md (+ tokens, manifest)
        → coding agent builds UI from that Package
```

## Docs (read in this order)

| Doc | Purpose |
|-----|---------|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Kernel, surfaces, data flow, extension seams |
| [`docs/AGENT-SPEC.md`](docs/AGENT-SPEC.md) | Product scope, Package format, success criteria |
| [`GLOSSARY.md`](GLOSSARY.md) | Domain terms (Package, Extract, Consumer, …) |
| [`AGENTS.md`](AGENTS.md) | Rules for agents on this repo and Package consumers |
| [`docs/superpowers/specs/2026-12-10-brandprint-architecture-design.md`](docs/superpowers/specs/2026-12-10-brandprint-architecture-design.md) | Architecture design record |
| [`docs/superpowers/plans/2026-12-07-brandprint-v1.md`](docs/superpowers/plans/2026-12-07-brandprint-v1.md) | Implementation plan |

## Install (target — after package scaffold)

```bash
# editable install (from repo)
python -m pip install -e ".[dev]"
playwright install chromium
```

### CLI

```bash
brandprint https://example.com -o ./design-system
brandprint https://example.com --pages 5 --dark --mode inspired
```

### MCP (Cursor / Claude / Codex)

```json
{
  "mcpServers": {
    "brandprint": {
      "command": "python",
      "args": ["-m", "brandprint.mcp_server"]
    }
  }
}
```

Tools (planned): `extract_design_system`, `lint_design_md` (and DESIGN.md-focused extract variant).

### Agent Skill

Ship `skills/brandprint/SKILL.md` so the IDE agent knows when to extract and how to **consume** the Package (build only from tokens/rules). Ecosystem install (e.g. `npx skills add …`) when published.

## Usage in chat

1. *“Extract / use https://example.com’s design system for this project.”*  
2. Agent runs CLI or MCP → writes `design-system/`.  
3. *“Build a hero + features section with that system.”*  
4. Agent reads `DESIGN.md` and implements UI without inventing a new palette.

## Output Package

```text
design-system/
  DESIGN.md        # canonical YAML tokens + Markdown prose
  tokens.json      # machine export
  manifest.json    # sources, timestamps, warnings
  evidence/        # optional
```

Lint target: `npx @google/design.md lint design-system/DESIGN.md`

## Accuracy & limits

- **High:** measured colors, type metrics, spacing, radius, shadows (`getComputedStyle`)  
- **Medium:** semantic names (`primary`), do/don’ts, section narrative  
- **Out of v1:** logged-in apps, canvas/WebGL-only UI, guaranteed bot bypass  
- Output is **inspired/extracted analysis**, not an official brand kit  

Reading the Package in Cursor does **not** require MCP — it is a normal project file. MCP helps run extract and (later) query tokens; a Skill keeps Consumers disciplined.

## Roadmap (short)

- v1: website Extract + Package + CLI + MCP + Skill  
- v1.1: drift vs `manifest.json`  
- Later: Consumer Skills for richer build guidance; source adapters for screenshots / decks → same Package shape  

## License

MIT planned on first public release.
