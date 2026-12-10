# brandprint v1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a local Python CLI + MCP server that extracts a multi-page public site’s design system into a lint-valid `DESIGN.md` package (plus `tokens.json` / `manifest.json`) with no required API key.

**Architecture:** Hybrid C — in-process Playwright capture → deterministic clustering → DESIGN.md + package writer → CLI and stdio MCP share one `extract()` API. Optional LLM prose is a later hook, not on the critical path.

**Tech Stack:** Python 3.11+, Playwright (Chromium), Pydantic v2, Typer (CLI), MCP Python SDK (`mcp`), pytest, `@google/design.md` (Node) for lint in CI/dev.

**Spec:** [`docs/AGENT-SPEC.md`](../../AGENT-SPEC.md)

## Global Constraints

- Product name / CLI / MCP id / package: `brandprint`
- Core extraction: **no API key**; free and local
- Browser: Playwright Chromium + `getComputedStyle`
- v1 surfaces: **public marketing pages only** (no auth)
- Default: multi-page; user can pass exact URLs / page count
- Dark mode: capture when site supports it
- Output: Google DESIGN.md schema + disclaimer + font substitutes
- Check `robots.txt`; warn on ToS; label inspired/extracted analysis
- Human UX v1: Markdown only (preview HTML optional later)
- Commits only when the user asks (per user rules)

---

## File structure (target)

```text
brandprint/
  pyproject.toml
  README.md
  src/brandprint/
    __init__.py
    __main__.py              # python -m brandprint
    cli.py                   # Typer entry
    mcp_server.py            # stdio MCP
    models.py                # Pydantic: RawCapture, TokenSet, Manifest, ExtractOptions
    browser/
      __init__.py
      capture.py             # navigate, scroll, cookies, computed styles, viewports
      robots.py              # robots.txt check
    cluster/
      __init__.py
      colors.py
      typography.py
      spacing.py
      surfaces.py            # radius, shadows
      components.py          # button/input/card heuristics + hover samples
      motion.py
    emit/
      __init__.py
      design_md.py           # YAML + prose → DESIGN.md string
      tokens_json.py         # DTCG-ish export
      package.py             # write design-system/ tree + manifest
      lint.py                # subprocess @google/design.md lint
    pipeline.py              # extract(options) -> PackageResult
  tests/
    test_models.py
    test_cluster_colors.py
    test_emit_design_md.py
    test_pipeline_unit.py
    fixtures/
      raw_capture_minimal.json
  examples/
    mcp.cursor.json
```

---

### Task 1: Package scaffold

**Files:**
- Create: `pyproject.toml`
- Create: `src/brandprint/__init__.py`
- Create: `src/brandprint/__main__.py`
- Create: `src/brandprint/models.py`
- Create: `tests/test_models.py`

**Interfaces:**
- Produces: `ExtractOptions`, `PackageResult` stubs in `models.py`; package version `__version__ = "0.1.0"`

- [ ] **Step 1: Create `pyproject.toml`**

```toml
[project]
name = "brandprint"
version = "0.1.0"
description = "Extract a website design system into AI-readable DESIGN.md"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
  "playwright>=1.49.0",
  "pydantic>=2.7",
  "typer>=0.12",
  "mcp>=1.1.0",
  "httpx>=0.27",
]

[project.optional-dependencies]
dev = ["pytest>=8.0", "pytest-asyncio>=0.24"]

[project.scripts]
brandprint = "brandprint.cli:app"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/brandprint"]

[tool.pytest.ini_options]
pythonpath = ["src"]
testpaths = ["tests"]
```

- [ ] **Step 2: Add models + version**

`src/brandprint/__init__.py`:

```python
__version__ = "0.1.0"
```

`src/brandprint/models.py` — define at minimum:

```python
from pydantic import BaseModel, Field, HttpUrl

class ExtractOptions(BaseModel):
    urls: list[str] = Field(min_length=1)
    output_dir: str = "design-system"
    pages: int = 3
    dark: bool = False
    check_robots: bool = True
    mode: str = "inspired"  # inspired | own-site

class PackageResult(BaseModel):
    output_dir: str
    design_md_path: str
    tokens_path: str | None = None
    manifest_path: str | None = None
    warnings: list[str] = Field(default_factory=list)
```

- [ ] **Step 3: Failing/passing model test**

```python
# tests/test_models.py
from brandprint.models import ExtractOptions

def test_extract_options_defaults():
    opts = ExtractOptions(urls=["https://example.com"])
    assert opts.output_dir == "design-system"
    assert opts.pages == 3
    assert opts.dark is False
```

- [ ] **Step 4: Install editable + run test**

```bash
cd ~/Development/brandprint
python -m pip install -e ".[dev]"
pytest tests/test_models.py -v
```

Expected: PASS

- [ ] **Step 5: Commit only if user asks**

---

### Task 2: Robots helper + browser capture (single page)

**Files:**
- Create: `src/brandprint/browser/robots.py`
- Create: `src/brandprint/browser/capture.py`
- Create: `src/brandprint/browser/__init__.py`
- Create: `tests/test_robots.py`
- Extend: `src/brandprint/models.py` with `RawCapture`, `ElementStyleSample`

**Interfaces:**
- Consumes: `ExtractOptions` URLs
- Produces: `async def capture_page(url: str, *, dark: bool = False, viewport: tuple[int,int] = (1440,900)) -> RawCapture`
- Produces: `def robots_allowed(url: str) -> tuple[bool, str]`

- [ ] **Step 1: Extend models for raw capture**

```python
class ElementStyleSample(BaseModel):
    tag: str
    role: str | None = None
    text_preview: str = ""
    styles: dict[str, str]

class RawCapture(BaseModel):
    url: str
    viewport: tuple[int, int]
    dark: bool = False
    css_variables: dict[str, str] = Field(default_factory=dict)
    samples: list[ElementStyleSample] = Field(default_factory=list)
    screenshot_png: bytes | None = None  # optional; skip in unit tests
    title: str = ""
```

- [ ] **Step 2: Implement `robots_allowed` with httpx** (parse simple `User-agent: *` Disallow; on fetch failure return `(True, "robots unreachable")` with warning semantics documented)

- [ ] **Step 3: Test robots with a tiny fixture string parser** (unit-test the parser; don’t hit network in CI default)

- [ ] **Step 4: Implement `capture_page`**

Playwright flow:
1. Launch Chromium
2. Optional `emulate_media(color_scheme="dark")` when `dark`
3. Goto URL, wait `networkidle` or timeout 15s
4. Try dismiss cookie buttons via common selectors (`Accept`, `Agree`, `[id*="cookie"] button`)
5. Scroll page height once to trigger lazy content
6. Evaluate JS: collect `:root` CSS variables + up to N visible elements’ `getComputedStyle` keys: `color`, `backgroundColor`, `fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `padding`, `margin`, `borderRadius`, `boxShadow`, `transitionDuration`, `transitionTimingFunction`
7. Return `RawCapture` (screenshot optional via `page.screenshot(full_page=True)`)

- [ ] **Step 5: Manual smoke (not CI-required)**

```bash
python -c "import asyncio; from brandprint.browser.capture import capture_page; print(asyncio.run(capture_page('https://example.com')).title)"
```

After: `playwright install chromium`

---

### Task 3: Clustering (colors, type, spacing, surfaces)

**Files:**
- Create: `src/brandprint/cluster/*.py`
- Create: `src/brandprint/models.py` additions: `TokenSet`
- Create: `tests/test_cluster_colors.py`
- Create: `tests/fixtures/raw_capture_minimal.json`

**Interfaces:**
- Consumes: `list[RawCapture]`
- Produces: `def build_token_set(captures: list[RawCapture]) -> TokenSet`

`TokenSet` fields: `colors: dict[str,str]`, `typography: dict`, `spacing: dict[str,str]`, `rounded: dict[str,str]`, `shadows: list[str]`, `motion: dict`, `components: dict`, `breakpoints: list[int]`, `font_substitutes: dict[str,str]`, `warnings: list[str]`

- [ ] **Step 1: Write fixture JSON** with 8–12 fake samples (canvas white, ink dark, primary blue button, body text)

- [ ] **Step 2: Failing test — primary/canvas/ink inferred**

```python
def test_cluster_assigns_canvas_ink_primary():
    from brandprint.cluster import build_token_set
    from brandprint.models import RawCapture
    import json
    from pathlib import Path
    data = json.loads(Path("tests/fixtures/raw_capture_minimal.json").read_text())
    ts = build_token_set([RawCapture.model_validate(data)])
    assert "canvas" in ts.colors
    assert "ink" in ts.colors
    assert "primary" in ts.colors
```

- [ ] **Step 3: Implement clustering heuristics**
  - Normalize colors to hex; cluster by frequency × painted role
  - Largest bg → `canvas`; most common text on canvas → `ink`; chromatic button fill → `primary`
  - Font sizes → typography roles (display/heading/body/caption)
  - Padding/margin unique px values → spacing scale snapped to 2/4/8 grid when close
  - borderRadius → rounded scale; boxShadow → elevation list
  - Proprietary font map stub: `{"Sohne": "Inter", "SF Pro Display": "Inter"}` merge into `font_substitutes`

- [ ] **Step 4: pytest until green**

---

### Task 4: DESIGN.md emitter + disclaimer + lint wrapper

**Files:**
- Create: `src/brandprint/emit/design_md.py`
- Create: `src/brandprint/emit/lint.py`
- Create: `tests/test_emit_design_md.py`

**Interfaces:**
- Consumes: `TokenSet`, `ExtractOptions`, source URLs
- Produces: `def render_design_md(token_set: TokenSet, *, name: str, description: str, urls: list[str], mode: str) -> str`
- Produces: `def lint_design_md(path: str) -> tuple[bool, str]`

- [ ] **Step 1: Test that output contains YAML fences/`---` front matter, `## Overview`, disclaimer string, `{colors.primary}` refs**

Disclaimer exact string:

```text
Inspired/extracted analysis from public pages — not an official brand kit.
```

- [ ] **Step 2: Implement `render_design_md`**
  - Front matter: `version: alpha`, `name`, `description`, `colors`, `typography`, `rounded`, `spacing`, `motion`, `components`
  - Body sections matching AGENT-SPEC §4.2
  - Typography section lists substitutes from `TokenSet.font_substitutes`
  - Known Gaps lists `token_set.warnings`

- [ ] **Step 3: Implement lint via subprocess**

```python
def lint_design_md(path: str) -> tuple[bool, str]:
    import shutil, subprocess
    if not shutil.which("npx"):
        return True, "npx missing — skipped lint"
    proc = subprocess.run(
        ["npx", "--yes", "@google/design.md", "lint", path],
        capture_output=True, text=True
    )
    ok = proc.returncode == 0
    return ok, proc.stdout + proc.stderr
```

- [ ] **Step 4: Generate a temp DESIGN.md in test and assert structural checks; optionally skip npx lint if offline**

---

### Task 5: Package writer + pipeline orchestration

**Files:**
- Create: `src/brandprint/emit/tokens_json.py`
- Create: `src/brandprint/emit/package.py`
- Create: `src/brandprint/pipeline.py`
- Create: `tests/test_pipeline_unit.py`

**Interfaces:**
- Produces: `async def extract(options: ExtractOptions) -> PackageResult`

Pipeline:
1. Resolve URL list (explicit URLs, else seed URL + discover up to `pages` same-origin links from `<a href>`)
2. For each URL: robots check → `capture_page` (and second pass dark if `options.dark`)
3. `build_token_set`
4. `render_design_md`
5. Write `output_dir/DESIGN.md`, `tokens.json`, `manifest.json`, optional `evidence/*.png`
6. Lint DESIGN.md; append warnings if lint fails (still write files; set warning)
7. Return `PackageResult`

`manifest.json` shape:

```json
{
  "tool": "brandprint",
  "version": "0.1.0",
  "mode": "inspired",
  "source_urls": ["https://example.com"],
  "captured_at": "ISO-8601",
  "dark": false,
  "warnings": []
}
```

- [ ] **Step 1: Unit-test pipeline with monkeypatched `capture_page` returning fixture captures**
- [ ] **Step 2: Implement `package.write_package(...)` and `pipeline.extract`**
- [ ] **Step 3: pytest green**

---

### Task 6: CLI (`brandprint`)

**Files:**
- Create: `src/brandprint/cli.py`
- Modify: `src/brandprint/__main__.py`

**Interfaces:**
- Typer app callable as `brandprint` / `python -m brandprint`

```text
brandprint URL [URL ...]
  -o/--output PATH
  --pages N
  --dark
  --mode inspired|own-site
  --no-robots-check
  --lint/--no-lint
```

- [ ] **Step 1: Implement CLI calling `asyncio.run(extract(...))`; print output paths and warnings**
- [ ] **Step 2: Manual smoke on `https://example.com`**
- [ ] **Step 3: Document commands in README**

---

### Task 7: MCP server

**Files:**
- Create: `src/brandprint/mcp_server.py`
- Create: `examples/mcp.cursor.json`

**Interfaces:**
- Tools:
  - `extract_design_system(url: str, output_dir: str = "design-system", pages: int = 3, dark: bool = False, mode: str = "inspired", urls: list[str] | None = None) -> str` (JSON summary of `PackageResult`)
  - `lint_design_md(path: str) -> str`

- [ ] **Step 1: Implement stdio server with MCP SDK registering the two tools; tools call `pipeline.extract` / `emit.lint`**
- [ ] **Step 2: Add `examples/mcp.cursor.json`**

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

- [ ] **Step 3: README section — Cursor / Claude Code install**

---

### Task 8: Quality spike + heuristic tune

**Files:**
- Create: `docs/spike-notes.md`
- Possibly tune: `src/brandprint/cluster/*.py`

- [ ] **Step 1: Run brandprint on `example.com`, one real marketing site (e.g. aiaassociation.ge), and one reference (stripe.com or vercel.com)**
- [ ] **Step 2: Compare mentally/notes to brandmd/dembrandt DESIGN.md richness (sections, components, dark)**
- [ ] **Step 3: Port only high-value heuristics that fail the spike (hover buttons, multi-page merge, dark class)**
- [ ] **Step 4: Ensure `@google/design.md lint` clean on spike outputs**

---

### Task 9: Docs polish for GitHub share

**Files:**
- Modify: `README.md`
- Create: `LICENSE` (MIT recommended)
- Create: `.gitignore` (`__pycache__/`, `.venv/`, `design-system/`, `evidence/`)

- [ ] **Step 1: README — install, Playwright Chromium, CLI examples, MCP config, disclaimer, ToS note**
- [ ] **Step 2: MIT LICENSE**
- [ ] **Step 3: Final manual path: extract → open DESIGN.md → ask coding agent to build a hero using only tokens**

---

## Spec coverage checklist

| Spec requirement | Task |
|------------------|------|
| Python CLI + MCP | 6, 7 |
| Playwright getComputedStyle | 2 |
| Multi-page + user URLs | 5 |
| Dark mode | 2, 5 |
| Full foundations + components + motion/icons notes | 3, 4 |
| DESIGN.md + tokens + manifest | 4, 5 |
| Lint | 4, 5 |
| Disclaimer + font substitutes | 4, 3 |
| robots + ToS docs | 2, 9 |
| No API key core path | 5 |
| Inspired + own-site mode flag | 5, 6 |
| Markdown-first human UX | 4, 9 |
| Hybrid C (no hard dep on brandmd CLI) | all; spike in 8 |

## Out of plan (explicit)

- Auth / logged-in crawl  
- Drift service  
- Hosted SaaS  
- Rich web gallery  
- Required LLM  

---

## Execution handoff

Plan complete and saved to `docs/superpowers/plans/2026-12-07-brandprint-v1.md`.

**Two execution options:**

1. **Subagent-Driven (recommended)** — fresh subagent per task, review between tasks  
2. **Inline Execution** — execute tasks in this session with checkpoints  

Which approach?
