# brandprint

Local design-memory product: extract a website’s visual system into an AI-readable Package for coding agents.

## Language

**Package**:
The on-disk design-system output written into a user’s project — at minimum `DESIGN.md`, usually also `tokens.json` and `manifest.json`.
_Avoid_: export bundle, dump, kit

**DESIGN.md**:
The canonical dual-audience file in a Package: YAML tokens plus Markdown prose, following the Google Labs DESIGN.md shape.
_Avoid_: style guide doc, tokens file (those are companions)

**TokenSet**:
The clustered, semantic token tree produced after capture (colors, typography, spacing, radius, motion, components, …) before emit.
_Avoid_: raw CSS, palette dump

**RawCapture**:
Browser-sampled data for one URL/viewport (computed styles, CSS variables, optional screenshot metadata).
_Avoid_: screenshot-only capture, scrape

**Extract**:
The end-to-end operation from options → Package on disk (`pipeline.extract`).
_Avoid_: scrape, crawl (crawl may be a step inside Extract)

**Kernel**:
The shared library behind CLI, MCP, and Skill — centered on `extract()`.
_Avoid_: agent loop, platform, backend

**Surface**:
A thin entrypoint that calls the Kernel — CLI, MCP server, or Agent Skill instructions.
_Avoid_: frontend, UI, app

**Skill**:
An IDE-installable procedure (`SKILL.md`) that teaches when to Extract and how a Consumer must use the Package.
_Avoid_: plugin, MCP server (MCP is a different Surface)

**Consumer**:
A coding agent (or human) that reads a Package and builds UI or other artifacts from it.
_Avoid_: end user only, brandprint itself

**Enrich**:
Optional prose/semantic pass over a TokenSet (overview, do/don’ts, naming); never required for core Extract.
_Avoid_: full agent reasoning, UI generation

**Inspired mode**:
Extract from a public reference site as visual direction, not as an official brand kit.
_Avoid_: clone mode, steal brand

**Own-site mode**:
Extract from the user’s own marketing site into a project design system (same pipeline; different intent/labeling).
_Avoid_: production audit SaaS

**Provenance**:
Recorded source URLs, timestamps, viewports, confidence, and gaps attached to a Package (especially `manifest.json` and Known Gaps).
_Avoid_: analytics, telemetry

**Capability**:
A discrete Kernel-backed operation beyond Extract (e.g. lint, later drift) exposed via Surfaces.
_Avoid_: subagent, persona
