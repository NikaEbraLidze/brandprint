# brandprint — Architecture

**Status:** locked (2026-12-10)  
**Spec:** [`AGENT-SPEC.md`](AGENT-SPEC.md) · **Glossary:** [`../GLOSSARY.md`](../GLOSSARY.md)  
**Design record:** [`superpowers/specs/2026-12-10-brandprint-architecture-design.md`](superpowers/specs/2026-12-10-brandprint-architecture-design.md)

---

## 1. Intent

brandprint is a **design memory layer**: it measures public websites, clusters styles into a TokenSet, and writes a Package (`DESIGN.md` + companions) that coding agents can reuse.

It is **not**:

- a hosted website or SaaS
- an LLM that builds UI, slides, or photos
- a required-API-key cloud service

UI (and later other media) is built by **Consumer** agents/Skills that read the Package from disk.

---

## 2. Shape: one kernel, three surfaces

```text
┌─────────────────────────────────────────────────────────┐
│  Surfaces (thin adapters)                               │
│    CLI  ·  MCP (stdio)  ·  Agent Skill (SKILL.md)       │
└───────────────────────────┬─────────────────────────────┘
                            │ same options / result types
                            ▼
┌─────────────────────────────────────────────────────────┐
│  Kernel — pipeline.extract(options) → PackageResult     │
│                                                         │
│    browser/ → cluster/ → enrich?/ → emit/ → disk write  │
└─────────────────────────────────────────────────────────┘
```

| Surface | Role |
|---------|------|
| **CLI** | Human + agent shell entry (`brandprint …`) |
| **MCP** | IDE connectors; structured tools (`extract_design_system`, `lint_design_md`, …) |
| **Skill** | Teaches *when* to extract and *how* Consumers must use the Package |

**MCP is not required to read the Package.** After extract, Consumers open `design-system/DESIGN.md` like any project file. MCP shines for install UX and typed tool calls.

---

## 3. Data flow

```mermaid
flowchart TD
  user[User_in_IDE]
  skill[Skill]
  cli[CLI]
  mcp[MCP]
  extract[pipeline_extract]
  capture[browser_capture]
  tokens[cluster_TokenSet]
  enrich[enrich_optional]
  emit[emit_package]
  pkg[Package_on_disk]
  consumer[Consumer_builds_UI]

  user --> skill
  skill --> cli
  skill --> mcp
  cli --> extract
  mcp --> extract
  extract --> capture --> tokens --> enrich --> emit --> pkg
  pkg --> consumer
```

### Stages

1. **Resolve URLs** — seed URL(s), optional same-origin discovery up to `pages`, robots check  
2. **Capture** — Playwright Chromium; `getComputedStyle`, CSS variables, viewports; optional dark  
3. **Cluster** — deterministic TokenSet (colors, type, spacing, radius, shadows, motion, component recipes)  
4. **Enrich (optional)** — prose / semantic naming / do-don’t; **no-op** when no model configured  
5. **Emit** — DESIGN.md (YAML + Markdown), `tokens.json`, `manifest.json`, optional evidence  
6. **Lint** — `@google/design.md`; failures become warnings on PackageResult  
7. **Return** — paths + summary to CLI/MCP caller  

---

## 4. Target module layout

```text
src/brandprint/
  __init__.py
  __main__.py
  models.py              # ExtractOptions, RawCapture, TokenSet, PackageResult, …
  pipeline.py            # extract(options) -> PackageResult   ← deep external seam
  cli.py                 # Typer → extract
  mcp_server.py          # stdio MCP → extract / lint
  browser/
    capture.py
    robots.py
  cluster/
    colors.py
    typography.py
    spacing.py
    surfaces.py
    components.py
    motion.py
  enrich/
    __init__.py          # ProseEnricher protocol; NullEnricher default
  emit/
    design_md.py
    tokens_json.py
    package.py
    lint.py

skills/brandprint/
  SKILL.md               # extract + consume discipline for IDE agents

tests/
  …                      # unit tests against models / cluster / emit / pipeline fakes
```

### Seam rules

- **External seam:** `async def extract(options: ExtractOptions) -> PackageResult`  
  Callers (CLI, MCP, tests) should not need browser/cluster internals.
- **Enrich seam:** optional adapter; core path never imports a paid SDK as required.
- **One adapter today for enrich** may be a no-op; a second (API/local model) makes the seam real — do not over-abstract earlier.
- Prefer **depth**: few methods, hide crawl/cookie/heuristic complexity inside modules.

---

## 5. Confidence model

| Kind | Source | Confidence |
|------|--------|------------|
| Measured values | `getComputedStyle`, CSS variables | High |
| Semantic roles (`primary`, `ink`, …) | Frequency / paint heuristics (± optional enrich) | Medium — document in Known Gaps |
| Section / visual philosophy | DOM structure + templates (± optional enrich) | Medium |
| Official brand ownership | Never claimed | N/A — disclaimer always |

Always write the inspired/extracted analysis disclaimer into DESIGN.md.

---

## 6. Extension points (roadmap, not v1 scope)

### 6.1 New capabilities (same product)

Add tools/commands that reuse browser + Package types:

- `lint` (v1)
- `drift` / re-crawl vs `manifest.json` (v1.1+)
- `audit` (inspired vs own-site compare)

These are **capabilities**, not a single autonomous LLM orchestrator.

### 6.2 Consumer Skills (outside or beside the kernel)

Skills that **read** the Package and produce work:

- build marketing UI from DESIGN.md  
- later: restyle slides / images using the same tokens  

brandprint may ship a reference Skill for extract+consume; generation Skills can live in the user’s agent skill folders.

### 6.3 Future source adapters

Same Package shape, different capture front-ends:

| Adapter | Input | Notes |
|---------|-------|-------|
| `website` (v1) | URL | Playwright |
| `screenshot` (later) | image | vision/heuristics → TokenSet |
| `deck` (later) | pptx / PDF | theme extraction |

Do not fork DESIGN.md schema per modality.

---

## 7. Runtime & dependencies

- Python 3.11+  
- Playwright + Chromium (local)  
- Pydantic models at the extract seam  
- Node/`npx` only for `@google/design.md` lint (skip with warning if unavailable)  
- No required cloud LLM for core path  

---

## 8. Error & stop conditions

Surfaces must surface clear, actionable errors:

- robots disallow / fetch failure (warn or stop per options)  
- navigation timeout / empty render / bot wall  
- lint failure (write Package + warn; do not claim clean success)  
- missing Chromium (instruct `playwright install chromium`)  

Long Playwright runs may later expose job status via MCP; v1 may run synchronously with generous timeouts.

---

## 9. What to read next

- Product scope & format: [`AGENT-SPEC.md`](AGENT-SPEC.md)  
- Implementation tasks: [`superpowers/plans/2026-12-07-brandprint-v1.md`](superpowers/plans/2026-12-07-brandprint-v1.md)  
- Agent working rules: [`../AGENTS.md`](../AGENTS.md)  
