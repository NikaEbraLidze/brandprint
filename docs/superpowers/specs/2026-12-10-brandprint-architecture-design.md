# brandprint architecture design

**Date:** 2026-12-10  
**Status:** approved  
**Supersedes conflicts with:** older “MCP-only delivery” wording in early drafts  
**Normative docs after this record:** [`docs/ARCHITECTURE.md`](../../ARCHITECTURE.md), [`docs/AGENT-SPEC.md`](../../AGENT-SPEC.md), [`GLOSSARY.md`](../../../GLOSSARY.md), [`AGENTS.md`](../../../AGENTS.md)

---

## Problem

Coding agents need a stable, on-disk design system from a live URL so they can rebuild UI on-brand. Users will not use a separate website for this — they want install-into Cursor/Claude and run from chat.

## Goals

- Extract full design systems (foundations, components, section/layout narrative, provenance) into Google-shaped `DESIGN.md` Packages  
- Work locally with **no required API key**  
- Deliver via **CLI + Agent Skill + MCP** sharing one kernel  
- Keep brandprint out of UI generation; Consumers build from the Package  

## Non-goals (v1)

- Hosted product, auth crawl, required LLM agent loop  
- Photo/pptx extraction and generation inside the kernel  
- Pixel-perfect clone guarantees  

## Decision: Hybrid C + three surfaces

**Chosen:** Deterministic Playwright capture → cluster → emit, with optional Enrich for prose. Surfaces = CLI, MCP, Skill.

**Rejected:**

| Option | Why not |
|--------|---------|
| Autonomous LLM agent loop as core | Unstable for measured tokens; API dependency; duplicates Consumer LLM |
| MCP-only delivery | Reading Package needs files + Skill; CLI needed for scripts/CI |
| Skill + CLI only (defer MCP) | Viable, but connectors UX matters to this product — ship MCP on same `extract()` |

## Delivery model

```text
Skill (procedure) → CLI or MCP → pipeline.extract → Package on disk → Consumer reads DESIGN.md
```

- **Files on disk = product**  
- **MCP = connector / structured tools** (not required for read-back)  
- **Skill = teach extract + consume discipline**  

## Accuracy contract

- High confidence: computed styles  
- Medium: semantic names, do/don’ts, section philosophy  
- Always: inspired/extracted disclaimer  

## Extension model

- New **Capabilities** (lint, drift, …) on the same kernel  
- New **Consumer Skills** for build-web / later slides-images  
- New **source adapters** (screenshot, deck) → same Package schema  

## Implementation follow-up

Execute [`docs/superpowers/plans/2026-12-07-brandprint-v1.md`](../plans/2026-12-07-brandprint-v1.md) with Skill treated as first-class (add Skill task alongside CLI/MCP). Do not scaffold code until this design and AGENT-SPEC remain the source of truth for the implementing agent.
