# brandprint — Spec & Brief

**Status:** approved (name + approach locked)  
**Product name:** `brandprint`  
**Repo path:** `~/Development/brandprint`  
**Approach:** Hybrid **C** (Python CLI/MCP/package/lint + in-process Playwright extract; optional LLM prose)  
**Last updated:** 2026-12-07  
**Language:** Python (CLI + MCP server), local-first, free/open

---

## 1. Product intent

Build **brandprint** — a **local Python AI agent + MCP server** that:

1. Takes a website URL (e.g. `https://aiassociation.ge`)
2. Extracts a **full design system** from live public pages via a real browser (`getComputedStyle`)
3. Writes an **AI-readable + human-readable** package into the user’s project
4. Lets coding agents (Cursor, Claude Code, Codex, Antigravity, etc.) **reuse that package** to build FE that matches colors, type, spacing, components, icons, motion, and patterns

**Audience (dual):**
- **Humans / designers** — Markdown preview is enough for v1
- **Coding agents** — default drop `DESIGN.md` (and optional full multi-file package) into the workspace so subsequent prompts stay on-brand

**Rollout:**
- Start: personal use, local
- Next: publish on GitHub for others (free, no paid API required for core extraction)

**Modes (user choice):**
- **Inspired-by brand** — extract a public reference site and use as visual direction (VoltAgent / awesome-design-md style)
- **Own-site audit** — extract the user’s own marketing site into a project design system

Logged-in / app-shell extraction is **out of v1** (may be requested later).

---

## 2. Primary user scenarios

### Scenario A — “Give me this site’s design system”
User in Cursor / Claude Code / Codex / Antigravity:

> “წამოიღე სრული დიზაინ სისტემა aiaassociation.ge საიტიდან”

Agent calls MCP → browser extraction → writes package into the repo → user (or agent) can open `DESIGN.md`.

### Scenario B — “Now build the page with that system”
After extraction:

> “გვერდზე გვინდა hero, features, pricing… ააწყვე იგივე ფერებით, ფონტებით, სექციების რიტმით”

Coding agent reads `DESIGN.md` (+ tokens) and implements UI constrained by those tokens/rules.

### Scenario C — Designer review
Designer opens Markdown (and later optional preview HTML) to check palette, type scale, do/don’ts — no separate web app in v1.

---

## 3. What the agent extracts (full v1 scope)

Ordered like a real design system (foundations → components → rules). Medium / Boldare / NN/g / Supernova aligned.

### 3.1 Foundations (tokens — normative)
| Area | Capture |
|------|---------|
| **Color** | Raw values + semantic roles (primary, ink, canvas, surface, border, muted, success/error if present). Light **and** dark if the site has them. |
| **Typography** | Families, stacks, size/weight/line-height/tracking scale, font features if detectable, `@font-face` / Google Fonts hints |
| **Spacing** | Margin/padding/gap clusters → scale (e.g. 4/8 base) |
| **Shape** | Border radius scale |
| **Elevation** | Box-shadow levels |
| **Motion** | Transition durations / easing where measurable; hover motion notes |
| **Layout** | Container max-width, grid hints, breakpoints (multi-viewport) |
| **Imagery / icons** | Favicon/logo URLs, icon system hints, photography / mockup geometry notes |

### 3.2 Components (with states)
Buttons, links, inputs, cards, nav, tags/chips, footer (and other repeating atoms).  
States: default / hover / focus / active / disabled where browser interaction can observe them.

### 3.3 Patterns & rules (prose — for humans + AI intent)
- Overview / visual theme / key characteristics  
- Whitespace & hierarchy philosophy  
- When-to-use / Do’s and Don’ts  
- Responsive collapsing strategy  
- Iteration guide for coding agents  
- Known gaps / low-confidence items  

### 3.4 Provenance
- Source URLs and page roles (home, pricing, …)  
- Capture timestamps, viewport(s)  
- Confidence / evidence notes  
- Explicit **inspired analysis, not official brand kit** disclaimer (recommended default)

### Depth controls
- **Default:** several public marketing pages (home + a few linked key pages)
- **User override:** exact URL list / page count
- **v1 surface:** public pages only (no auth)

---

## 4. Output package (storage format)

**Canonical dual-audience format:** Google Labs **DESIGN.md** (YAML tokens + Markdown prose), lintable with `@google/design.md`.

Aligned with prior research (VoltAgent awesome-design-md structure) and Google DESIGN.md schema:

### 4.1 Recommended on-disk layout

```text
design-system/                    # or project root — user configurable
  DESIGN.md                       # canonical: YAML + prose (AI + human)
  tokens.json                     # DTCG / machine export (optional but recommended)
  manifest.json                   # urls, pages, version, confidence, gaps
  evidence/                       # optional screenshots / sampled CSS notes
  preview.html                    # optional; not required for v1 human UX
```

**Default for coding agents:** at least `DESIGN.md` in a discoverable place (project root or `design-system/`).  
**Full package:** all of the above when user asks for “სრული სისტემა ფაილებით”.

### 4.2 DESIGN.md internal structure

**YAML (normative tokens):**
- `version`, `name`, `description`
- `colors`, `typography`, `rounded`, `spacing`, `motion`, `components`
- Cross-refs via `{colors.primary}`, `{typography.body-md}`, …

**Markdown sections (canonical):**
1. Overview  
2. Colors (Brand & Accent / Surface / Text / Semantic)  
3. Typography (Family / Hierarchy / Principles / Substitutes)  
4. Layout (Spacing / Grid / Whitespace)  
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
- Broken `{token}` refs must fail before “success” is reported to the user/agent

### 4.5 Storage / versioning
- **v1:** write into the **current git project** (and this tool’s own GitHub repo for the agent code)
- Re-crawl / drift detection: **undecided** → recommended later as `manifest.json` baseline + optional `compute_drift`

---

## 5. Agent architecture

Combine **deterministic pipeline** + **optional LLM enrichment** + **MCP tool surface**.

```text
User / IDE agent
    │
    ▼
MCP tools / CLI
    │
    ├─► Browser harness (Playwright + Chromium)
    │     crawl/select pages → hydrate → dismiss cookies
    │     getComputedStyle + CSS variables + hover/focus samples
    │     multi-viewport (desktop / tablet / mobile)
    │     optional dark preference / .dark / data-theme
    │
    ├─► Token clusterer (deterministic)
    │     colors, type, spacing, radius, shadows, breakpoints
    │     component recipe heuristics
    │
    ├─► DESIGN.md writer
    │     YAML tokens + prose sections
    │     optional LLM for semantic naming / do-don't / overview
    │     (core extraction must work with NO API key)
    │
    ├─► Linter + confidence / gaps
    │
    └─► Write package to disk → return paths + summary to caller
```

### Design principles (from agentic-system notes + DS articles)
- **Control loop & harness:** context → model/tools → observations → stop conditions  
- **Tools with schemas:** timeouts, clear errors (bot wall, empty render)  
- **Measured vs judged:** CSS measurements ≠ semantic roles; mark confidence  
- **Foundations before components** in both extraction narration and docs  
- **Queryable later:** v1 writes files; MCP can also return DESIGN.md text for in-session use (Supernova Stage 2→3)

### Free / local constraints
- No required paid API for extraction  
- Optional LLM (user’s own key / local model) only for prose enrichment  
- Prefer Playwright Chromium (local)

---

## 6. MCP surface (v1 draft)

Transport: **stdio** (Cursor, Claude Code, Codex, Antigravity compatible).

| Tool | Purpose |
|------|---------|
| `extract_design_system` | URL (+ optional pages/paths, dark, output dir) → write package → return paths + short summary |
| `extract_design_md` | Same, but emphasize DESIGN.md-only / return markdown |
| `lint_design_md` | Validate existing DESIGN.md |
| `get_extraction_status` | If async jobs are used (long Playwright runs) |

**Config example (illustrative):**

```json
{
  "mcpServers": {
    "brandprint": {
      "command": "python",
      "args": ["-m", "brandprint.mcp"]
    }
  }
}
```

CLI twin of the same library:

```bash
brandprint https://example.com -o ./design-system
brandprint https://example.com --pages 5 --dark
brandprint https://example.com/a https://example.com/b --lint
```

---

## 7. Landscape research (what exists; how we differentiate)

Public tools already close to this problem (mostly Node + Playwright + MCP):

| Project | Notes |
|---------|--------|
| **brandmd** | DESIGN.md that passes `@google/design.md` lint; MCP `extract_design_md`; multi-URL; no API key by default |
| **dembrandt** | Rich tokens (motion, components, multi-page jobs); MCP tool suite; `--design-md` / DTCG; ToS warning |
| **DesignScan** | DESIGN.md + JSON/CSS; preview sheet; strict/CI mode |
| **designlang / design-extract** | Broad export set; drift; MCP job pattern |
| **Design-Extractor-MCP (Python)** | Python MCP; DTCG + shadcn + Tailwind + screenshot |
| **VoltAgent awesome-design-md** | Curated library of ~70+ brand DESIGN.md files (reference **output quality**, not extractor) |

**Differentiation goals for this Python agent:**
1. First-class **Google DESIGN.md** + lint (brandmd-level validity)  
2. **Full package** (manifest, tokens.json, evidence) not only one file  
3. **Multi-page default** + user-controlled depth  
4. **Light + dark** when present  
5. **Motion, icons, patterns, do/don’t** — not tokens-only dump  
6. MCP UX matching Scenario A/B (extract → files on disk → FE build)  
7. Clear **inspired vs own-site** mode and provenance  
8. MIT/open, documented for sharing on GitHub  

Reuse ideas freely; do not assume we must reimplement every heuristic from scratch — wrapping/extending open extractors is an option if license fits (decide in implementation plan).

---

## 8. Decisions locked from product interview

| # | Decision |
|---|----------|
| Audience | Personal first, then public GitHub share |
| Stack | Python agent + MCP |
| Modes | Inspired-by **and** own-site (user choice) |
| Consumers | Humans/designers + FE coding agents |
| Completeness | Full system needed for FE rebuild (not foundations-only) |
| Themes | Dark mode yes, if site has it |
| Motion / icons / guidelines | In scope for v1 |
| Page count | Default multi-page; user can set list/count |
| Auth pages | Not in v1 |
| Browser | Required (`getComputedStyle`) |
| Canonical format | DESIGN.md (+ package) per research above |
| Lint | Yes (`@google/design.md`) |
| Human UI v1 | Markdown preview enough |
| Runtime | Local first; free |
| Delivery | Files written into project for other agents to reuse |

---

## 9. Decisions & remaining choices

### Locked (2026-12-07)

| Topic | Decision |
|-------|----------|
| **ToS / robots** | Check `robots.txt`; docs warn about ToS; output labeled as analysis/reference |
| **Disclaimer in DESIGN.md** | Always include “Inspired/extracted analysis — not an official brand kit” |
| **Proprietary fonts** | Keep detected family + suggest open substitutes in Typography |
| **Drift / re-crawl** | Defer to v1.1; still write `manifest.json` in v1 |
| **LLM enrichment** | Optional; core path works with no API key |

### Name — locked

**`brandprint`** — CLI `brandprint`, MCP server id `brandprint`, Python package `brandprint`.

### Implementation approach — locked: **C (Hybrid)**

Python owns CLI, MCP, on-disk package, DESIGN.md emit, and lint. Deterministic Playwright extraction runs in-process. After a quality spike vs brandmd/dembrandt, port useful heuristics (not a hard runtime dependency on those CLIs). Optional LLM only for prose enrichment.

---

## 10. Non-goals (v1)

- Hosted SaaS / billing  
- Full Figma bidirectional sync  
- Authenticated app crawling  
- Autonomous write-back into third-party design systems (Supernova Stage 4)  
- Heavy human gallery web app (Markdown is enough)  
- Pixel-perfect clone guarantee (goal: coherent, token-faithful rebuild)

---

## 11. Success criteria

1. From Cursor/Claude: one natural-language ask → MCP extracts → `DESIGN.md` appears in project  
2. `npx @google/design.md lint DESIGN.md` passes  
3. Second prompt builds a landing section using **only** package tokens (no invented random palette)  
4. Works on a real Georgian marketing site (e.g. aiaassociation.ge) and a known reference (e.g. stripe.com)  
5. Zero required paid API for core path  
6. README makes MCP install trivial for Cursor / Claude Code / Codex  

---

## 12. Suggested implementation phases

1. **Spike** — Playwright Python: one URL → raw computed-style dump + cluster colors/type/spacing  
2. **DESIGN.md emitter** — map clusters → Google schema YAML + prose templates; add lint  
3. **Multi-page + dark + components/states**  
4. **Package writer** (`tokens.json`, `manifest.json`, evidence)  
5. **MCP server + CLI**  
6. **Polish** — cookie dismiss, bot detection warnings, font substitutes, disclaimer, README  
7. **GitHub share** — examples, fixtures, comparison to brandmd/dembrandt quality  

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

### Extractors / MCP (landscape)
- [brandmd](https://github.com/yuvrajangadsingh/brandmd)
- [dembrandt](https://github.com/dembrandt/dembrandt)
- [DesignScan extractor](https://www.npmjs.com/package/@designscan/extractor)
- [Design-Extractor-MCP (Python)](https://github.com/JhonnyCCM/Design-Extractor-MCP)
- [Reddit — design-memory CLI](https://www.reddit.com/r/ClaudeAI/comments/1r5nies/i_built_a_cli_that_extracts_design_systems_from/)

### Agentic architecture
- [Google Cloud — agentic AI design patterns](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system)
- [Awesome Agentic System Design](https://github.com/gtzheng/Awesome-Agentic-System-Design)

---

## 14. Next steps (process)

1. Confirm open-question defaults (section 9) and final repo name  
2. Approve this brief as the design direction  
3. Write an implementation plan (phased tasks + spike)  
4. Only then scaffold Python package / MCP entrypoints  

**Do not start full implementation until this document is explicitly approved.**
