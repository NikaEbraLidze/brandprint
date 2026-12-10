# brandprint — Spec & Brief

**Status:** approved (architecture locked 2026-12-10)  
**Product name:** `brandprint`  
**Repo path:** `~/Development/brandprint`  
**Approach:** Hybrid **C** — deterministic Playwright extract + optional LLM prose; surfaces = **CLI + Agent Skill + MCP** on one kernel  
**Last updated:** 2026-12-10  
**Language:** Python (library + CLI + MCP), local-first, free/open  
**Architecture:** [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) · **Glossary:** [`GLOSSARY.md`](../GLOSSARY.md)

---

## 1. Product intent

**brandprint** is a **design memory layer** for coding agents — not a UI builder and not a hosted website.

It:

1. Takes a website URL (e.g. `https://aiassociation.ge`)
2. Extracts a **full design system** from live public pages via a real browser (`getComputedStyle`)
3. Writes an **AI-readable + human-readable Package** into the user’s project (`DESIGN.md` + companions)
4. Lets **Consumer** coding agents (Cursor, Claude Code, Codex, Antigravity, …) reuse that Package to build FE that matches colors, type, spacing, components, icons, motion, **section structure / layout rhythm**, and patterns

**What brandprint owns:** extraction, packaging, lint, provenance.  
**What brandprint does not own (v1):** implementing pages, choosing frameworks, generating slides/photos.

**Audience (dual):**
- **Humans / designers** — Markdown preview is enough for v1
- **Coding agents** — discoverable `DESIGN.md` (and full multi-file Package) so subsequent prompts stay on-brand

**Delivery (where people use it):** install into IDE agents via **Skill + CLI + MCP** — not a standalone web app.

**Rollout:**
- Start: personal use, local
- Next: publish on GitHub (free; no paid API required for core extraction)

**Modes (user choice):**
- **Inspired-by brand** — extract a public reference site as visual direction (VoltAgent / awesome-design-md style quality bar)
- **Own-site audit** — extract the user’s own marketing site into a project design system

Logged-in / app-shell extraction is **out of v1**.

---

## 2. Primary user scenarios

### Scenario A — “Use this site’s design system”
User in Cursor / Claude Code / Codex / Antigravity:

> “წამოიღე სრული დიზაინ სისტემა aiaassociation.ge საიტიდან”  
> or: “Use https://example.com’s design system for this project”

IDE agent follows the **Skill** (or calls **MCP** / shells out to **CLI**) → browser extraction → Package written into the repo → user (or agent) can open `DESIGN.md`.

### Scenario B — “Now build the page with that system”
After extraction (Consumer agent; may be the same IDE session):

> “გვერდზე გვინდა hero, features, pricing… ააწყვე იგივე ფერებით, ფონტებით, სექციების რიტმით”

Coding agent reads `DESIGN.md` (+ tokens) and implements UI **constrained by those tokens/rules** — no invented palette.

### Scenario C — Designer review
Designer opens Markdown (and later optional preview HTML) to check palette, type scale, do/don’ts — no separate web app in v1.

---

## 3. What brandprint extracts (full v1 scope)

Ordered like a real design system (foundations → components → patterns). Medium / Boldare / NN/g / Supernova aligned. Output quality bar: curated DESIGN.md libraries such as VoltAgent awesome-design-md.

### 3.1 Foundations (tokens — normative)
| Area | Capture |
|------|---------|
| **Color** | Raw values + semantic roles (primary, ink, canvas, surface, border, muted, success/error if present). Light **and** dark if the site has them. |
| **Typography** | Families, stacks, size/weight/line-height/tracking scale, font features if detectable, `@font-face` / Google Fonts hints |
| **Spacing** | Margin/padding/gap clusters → scale (e.g. 4/8 base) |
| **Shape** | Border radius scale |
| **Elevation** | Box-shadow levels |
| **Motion** | Transition durations / easing where measurable; hover motion notes |
| **Layout** | Container max-width, grid hints, breakpoints (multi-viewport), section spacing rhythm |
| **Imagery / icons** | Favicon/logo URLs, icon system hints, photography / mockup geometry notes |

### 3.2 Components (with states)
Buttons, links, inputs, cards, nav, tags/chips, footer (and other repeating atoms).  
States: default / hover / focus / active / disabled where browser interaction can observe them.

### 3.3 Patterns, sections & rules (prose — for humans + AI intent)
- Overview / visual theme / key characteristics  
- **Section / page structure** — recurring marketing blocks (hero, features, pricing, FAQ, …), hierarchy, whitespace philosophy  
- When-to-use / Do’s and Don’ts  
- Responsive collapsing strategy  
- Iteration guide for coding agents  
- Known gaps / low-confidence items  

Measured CSS ≠ semantic judgment: mark confidence; Prefer foundations before components in docs and extraction order.

### 3.4 Provenance
- Source URLs and page roles (home, pricing, …)  
- Capture timestamps, viewport(s)  
- Confidence / evidence notes  
- Explicit **inspired analysis, not official brand kit** disclaimer (always)

### Depth controls
- **Default:** several public marketing pages (home + a few linked key pages)
- **User override:** exact URL list / page count
- **v1 surface:** public pages only (no auth)

### Accuracy expectations
| Layer | Expectation |
|-------|-------------|
| Computed styles (color, type metrics, spacing, radius, shadow) | High — measured in browser |
| Semantic token names, do/don’ts, section narrative | Medium — heuristics and/or optional LLM prose |
| Auth walls, canvas/WebGL UI, bot-blocked sites | Out of reliable scope |

---

## 4. Output package (storage format)

**Canonical dual-audience format:** Google Labs **DESIGN.md** (YAML tokens + Markdown prose), lintable with `@google/design.md`.

### 4.1 Recommended on-disk layout

```text
design-system/                    # or project root — user configurable
  DESIGN.md                       # canonical: YAML + prose (AI + human)
  tokens.json                     # DTCG / machine export (recommended)
  manifest.json                   # urls, pages, version, confidence, gaps
  evidence/                       # optional screenshots / sampled CSS notes
  preview.html                    # optional; not required for v1 human UX
```

**Default for coding agents:** at least `DESIGN.md` in a discoverable place (`design-system/` preferred).  
**Full package:** all of the above when the user asks for a complete system with files.

### 4.2 DESIGN.md internal structure

**YAML (normative tokens):**
- `version`, `name`, `description`
- `colors`, `typography`, `rounded`, `spacing`, `motion`, `components`
- Cross-refs via `{colors.primary}`, `{typography.body-md}`, …

**Markdown sections (canonical):**
1. Overview  
2. Colors (Brand & Accent / Surface / Text / Semantic)  
3. Typography (Family / Hierarchy / Principles / Substitutes)  
4. Layout (Spacing / Grid / Whitespace / section rhythm)  
5. Elevation & Depth  
6. Shapes  
7. Components (Buttons, Cards, Inputs, Nav, … + signature pieces)  
8. Do’s and Don’ts  
9. Responsive Behavior  
10. Iteration Guide  
11. Known Gaps (+ provenance)

### 4.3 Exports (v1 nice-to-have)
- CSS custom properties  
- Tailwind v4 `@theme` block  

Generated from the same token tree; DESIGN.md remains source of truth for agents.

### 4.4 Validation
- Run `@google/design.md lint` on every generated DESIGN.md  
- Broken `{token}` refs must fail before unqualified “success” is reported (files may still be written with warnings)

### 4.5 Storage / versioning
- **v1:** write into the **current project**  
- Re-crawl / drift: **v1.1+**; still write `manifest.json` in v1 as baseline

---

## 5. Architecture (summary)

One **kernel** (`extract()`), three **surfaces**, optional **enrich** adapter. Full detail: [`ARCHITECTURE.md`](ARCHITECTURE.md).

```text
User / IDE agent
    │
    ├─► Skill (when/how to extract + how Consumers must use the Package)
    ├─► MCP tools (stdio connectors)
    └─► CLI (`brandprint`)
            │
            ▼
        pipeline.extract(options)   ← single deep seam
            │
            ├─► browser/   Playwright + getComputedStyle
            ├─► cluster/   deterministic TokenSet
            ├─► enrich/    optional prose (no-op without API/local model)
            ├─► emit/      DESIGN.md + tokens + manifest + lint
            └─► write Package → return paths + summary
```

### Design principles
- **Files on disk are the product** — Consumers read the Package; MCP is not required for read-back  
- **Measured vs judged** — mark confidence; never pretend hex roles are official brand kits  
- **No required paid API** for core extraction  
- **Future capabilities** (drift, audit) = new tools on the same kernel, not a mega LLM agent  
- **Future modalities** (screenshot, pptx) = new source adapters → same Package shape; separate Consumer Skills build those media

### Free / local constraints
- Optional LLM (user’s key / local model) only for prose enrichment  
- Prefer Playwright Chromium (local)

---

## 6. Delivery surfaces (v1)

### 6.1 CLI

```bash
brandprint https://example.com -o ./design-system
brandprint https://example.com --pages 5 --dark
brandprint https://example.com/a https://example.com/b --lint
```

### 6.2 MCP (stdio)

| Tool | Purpose |
|------|---------|
| `extract_design_system` | URL (+ optional pages, dark, output dir, mode) → write Package → paths + summary |
| `lint_design_md` | Validate existing DESIGN.md |
| `extract_design_md` | Same extract path; emphasize DESIGN.md / return markdown when useful |

Config example:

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

### 6.3 Agent Skill

Installable `skills/brandprint/SKILL.md` (and ecosystem installers such as `npx skills add …` when published) that teaches the IDE agent to:

1. Run extract via CLI or MCP when the user asks to use a site’s design system  
2. Open / respect `design-system/DESIGN.md`  
3. Build UI using **only** Package tokens and rules (no invented colors/type)

MCP is the connector UX; the Skill is the procedure; the CLI is the kernel entrypoint. All three share one library.

---

## 7. Landscape research (what exists; how we differentiate)

| Project | Notes |
|---------|--------|
| **brandmd** | DESIGN.md that passes `@google/design.md` lint; MCP `extract_design_md`; multi-URL; no API key by default |
| **dembrandt** | Rich tokens (motion, components, multi-page jobs); MCP tool suite; `--design-md` / DTCG; ToS warning |
| **DesignScan** | DESIGN.md + JSON/CSS; preview sheet; strict/CI mode |
| **designlang / design-extract** | Broad export set; drift; MCP job pattern; Skill + rules emit |
| **extract-design-system** | Skills-first + CLI kernel + MCP shell (delivery pattern to mirror) |
| **Design-Extractor-MCP (Python)** | Python MCP; DTCG + shadcn + Tailwind + screenshot |
| **VoltAgent awesome-design-md** | Curated ~70+ brand DESIGN.md files (reference **output quality**, not an extractor) |

**Differentiation goals:**
1. First-class **Google DESIGN.md** + lint  
2. **Full Package** (manifest, tokens.json, evidence)  
3. **Multi-page default** + user-controlled depth  
4. **Light + dark** when present  
5. **Motion, icons, patterns, section structure, do/don’t** — not tokens-only  
6. **Skill + CLI + MCP** delivery matching Scenario A/B  
7. Clear **inspired vs own-site** mode and provenance  
8. MIT/open, documented for GitHub share  

---

## 8. Decisions locked from product interview

| # | Decision |
|---|----------|
| Audience | Personal first, then public GitHub share |
| Stack | Python kernel + CLI + MCP + Skill |
| Modes | Inspired-by **and** own-site (user choice) |
| Consumers | Humans/designers + FE coding agents |
| Completeness | Full system for FE rebuild (not foundations-only), including section/layout narrative |
| Themes | Dark mode yes, if site has it |
| Motion / icons / guidelines | In scope for v1 |
| Page count | Default multi-page; user can set list/count |
| Auth pages | Not in v1 |
| Browser | Required (`getComputedStyle`) |
| Canonical format | DESIGN.md (+ Package) |
| Lint | Yes (`@google/design.md`) |
| Human UI v1 | Markdown preview enough |
| Runtime | Local first; free |
| Delivery | Files in project + IDE install (not a website) |

---

## 9. Decisions locked (architecture session 2026-12-10)

| Topic | Decision |
|-------|----------|
| **Product role** | Design memory layer; does not build UI |
| **Independent LLM agent loop** | Not for v1 core; optional enrich only |
| **Delivery** | Skill + CLI + MCP on one `extract()` kernel |
| **MCP necessity** | Not required to *read* the Package; recommended for connectors / structured extract |
| **ToS / robots** | Check `robots.txt`; docs warn about ToS; analysis/reference labeling |
| **Disclaimer in DESIGN.md** | Always include inspired/extracted analysis disclaimer |
| **Proprietary fonts** | Keep detected family + suggest open substitutes |
| **Drift / re-crawl** | Defer to v1.1; write `manifest.json` in v1 |
| **LLM enrichment** | Optional; core path works with no API key |
| **Photo / pptx extractors** | Future source adapters + Consumer Skills — not v1 |
| **Name** | `brandprint` — CLI, MCP id, Python package |

### Implementation approach — locked: **C (Hybrid)**

Python owns CLI, MCP, Skill assets, on-disk Package, DESIGN.md emit, and lint. Deterministic Playwright extraction runs in-process. Optional LLM only for prose enrichment.

---

## 10. Non-goals (v1)

- Hosted SaaS / billing / standalone gallery website  
- Full Figma bidirectional sync  
- Authenticated app crawling  
- Autonomous write-back into third-party design systems  
- **UI / slide / photo generation inside brandprint** (Consumers and future Skills do that)  
- Required LLM or paid API for core extract  
- Pixel-perfect clone guarantee (goal: coherent, token-faithful rebuild)

---

## 11. Success criteria

1. From Cursor/Claude: one natural-language ask → Skill/MCP/CLI extracts → `DESIGN.md` appears in project  
2. `npx @google/design.md lint DESIGN.md` passes  
3. Second prompt builds a landing section using **only** Package tokens (no invented random palette)  
4. Works on a real Georgian marketing site (e.g. aiaassociation.ge) and a known reference (e.g. stripe.com)  
5. Zero required paid API for core path  
6. README makes Skill + MCP + CLI install clear for Cursor / Claude Code / Codex  

---

## 12. Suggested implementation phases

1. **Spike** — Playwright Python: one URL → raw computed-style dump + cluster colors/type/spacing  
2. **DESIGN.md emitter** — map clusters → Google schema YAML + prose templates; add lint  
3. **Multi-page + dark + components/states + section/layout notes**  
4. **Package writer** (`tokens.json`, `manifest.json`, evidence)  
5. **CLI + MCP server** sharing `extract()`  
6. **Skill** (`SKILL.md`) for extract + consume discipline  
7. **Polish** — cookie dismiss, bot warnings, font substitutes, disclaimer, README  
8. **GitHub share** — examples, fixtures, quality comparison to brandmd/dembrandt / awesome-design-md  

Detailed task plan: [`docs/superpowers/plans/2026-12-07-brandprint-v1.md`](superpowers/plans/2026-12-07-brandprint-v1.md) (Skill is first-class alongside MCP; architecture docs supersede conflicts).

---

## 13. Reference links

### Design systems (what to include / AI-readable)
- [NN/g — Design Systems 101](https://www.nngroup.com/articles/design-systems-101/)
- [Supernova — What is a design system](https://www.supernova.io/blog/what-is-a-design-system)
- [Supernova — Agentic design system](https://www.supernova.io/blog/what-is-an-agentic-design-system)
- [Boldare — DS for AI-assisted development](https://www.boldare.com/blog/design-system-ai-assisted-development/)
- [Medium — Design Systems with AI](https://medium.com/design-bootcamp/design-systems-with-ai-a-practical-guide-cfa0d2fb9249)
- [Fernando Ruiz — AI-readable design system](https://www.fernandoux.com/en/wiki/ai/ai-readable-design-system/)
- [Google Labs DESIGN.md spec](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md)
- [VoltAgent awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

### Extractors / MCP / Skills (landscape)
- [brandmd](https://github.com/yuvrajangadsingh/brandmd)
- [dembrandt](https://github.com/dembrandt/dembrandt)
- [DesignScan extractor](https://www.npmjs.com/package/@designscan/extractor)
- [Design-Extractor-MCP (Python)](https://github.com/JhonnyCCM/Design-Extractor-MCP)
- [extract-design-system](https://github.com/arvindrk/extract-design-system)
- [designlang — Cursor/Claude guide](https://designlang.app/guides/cursor-claude-design-system-mcp)

### Agentic architecture
- [Google Cloud — agentic AI design patterns](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system)
- [Skills vs MCP vs Subagents vs CLI](https://mcp.directory/blog/claude-skills-vs-mcp-vs-subagents-vs-cli-2026-decision-matrix)

---

## 14. Doc map for agents

| Doc | Read when |
|-----|-----------|
| [`README.md`](../README.md) | Install, quick start, accuracy limits |
| [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) | Module seams, data flow, extension points |
| [`GLOSSARY.md`](../GLOSSARY.md) | Canonical domain terms |
| [`AGENTS.md`](../AGENTS.md) | Rules for agents working on or consuming brandprint |
| [`docs/superpowers/specs/2026-12-10-brandprint-architecture-design.md`](superpowers/specs/2026-12-10-brandprint-architecture-design.md) | Architecture design record |

**Do not start full implementation until the architecture design record and this spec remain aligned and explicitly followed.**
