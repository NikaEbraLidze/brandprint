# AGENTS.md — brandprint

Rules for coding agents working **in this repository** and for agents **consuming a generated Package** in another project.

Canonical terms: [`GLOSSARY.md`](GLOSSARY.md). Architecture: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). Product scope: [`docs/AGENT-SPEC.md`](docs/AGENT-SPEC.md).

---

## A. Working on the brandprint codebase

1. **Product role:** brandprint is a design memory layer. Do not add UI page builders, slide generators, or photo editors into the Kernel for v1.
2. **One extract seam:** CLI and MCP must call `pipeline.extract` (or the documented lint helper). Do not fork crawl/emit logic into Surfaces.
3. **No required API key:** core Extract must work without an LLM. Put model calls only behind the Enrich adapter.
4. **Hybrid C:** Playwright in-process; deterministic cluster; emit Google-shaped DESIGN.md; lint with `@google/design.md` when available.
5. **Docs before silent scope creep:** if a change contradicts `docs/ARCHITECTURE.md` or `docs/AGENT-SPEC.md`, update those docs in the same change set or stop and ask.
6. **Commits:** only when the human explicitly asks.
7. **Implementation plan:** prefer task order in `docs/superpowers/plans/2026-12-07-brandprint-v1.md`, with Skill treated as first-class alongside MCP.

---

## B. Consuming a Package in a user project

When `design-system/DESIGN.md` (or the configured output dir) exists:

1. **Read the Package first** before inventing colors, type, spacing, or component recipes.
2. **Use token refs** (`{colors.primary}`, etc.) and YAML values — do not introduce off-palette hex or random fonts.
3. **Follow Layout + Components + Do’s/Don’ts + Iteration Guide** for section structure and rhythm, not only the color list.
4. **Respect Known Gaps** — if confidence is low, ask or stay conservative; do not silently “improve” the brand.
5. **Disclaimer:** treat the Package as inspired/extracted analysis, not an official brand kit, unless the project owner says otherwise (Own-site mode still is measured analysis).
6. **Re-extract** via brandprint CLI or MCP when the user wants an updated system; do not hand-edit measured tokens without saying so.

### Typical flow

```text
User: use https://example.com’s design system
  → run brandprint (CLI or MCP extract_design_system)
  → Package written under design-system/
User: build a hero / pricing section
  → read DESIGN.md (+ tokens.json)
  → implement using only Package tokens and rules
```

---

## C. Surfaces cheat sheet

| Need | Prefer |
|------|--------|
| Extract from chat with connectors | MCP `extract_design_system` |
| Extract from terminal / scripts | CLI `brandprint` |
| Teach when/how + consume discipline | Skill `skills/brandprint/SKILL.md` |
| Read tokens while coding | Open `DESIGN.md` on disk (MCP query tools are optional later) |
