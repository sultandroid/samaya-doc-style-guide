# Samaya Document Style Guide — Agent Instructions

For technical documents, costing and profile booklets issued by Samaya Factory, use the [Samaya Factory style guide](https://github.com/sultandroid/samaya-factory-doc-style-guide).

> Applies to all AI agents (Hermes, Kimi, Codex, Claude, pi) working on this repo.

## Purpose

This repo is the **canonical source of truth** for Samaya Investment document formatting. Every project repo (`aseer-museum-pm`, `samaya-profile`, etc.) references this repo for its style guide. Do not duplicate style rules in project repos — reference the path here.

## Structure

```
general/          → Shared style guides (all projects use these)
projects/         → Per-project overrides and customisations
assets/logos/     → Samaya + client logos
templates/        → Ready-to-use starter files
```

## Rules

1. **General guides are immutable** — update them only when the brand changes. Per-project overrides go in `projects/<name>/`.
2. **Logos** in `assets/logos/` are the canonical set. Never commit logos to project repos — reference these via path.
3. **Templates** are starter files. Copy them into a project, don't edit them in place.
4. **Every project** that uses this style guide must have a folder under `projects/` with:
   - `README.md` — what overrides exist and why
   - Any project-specific CSS, tokens, or template modifications
5. **Source traceability** — every style rule references the general guide it came from.

<!-- CHARTS-AND-PRINT -->
## Charts & Print — shared layer (mandatory)

`technical-references/_STYLES/_SHARED/CHARTS-AND-PRINT.md` applies to this style in full. Read it before producing any figure or
print-ready page. Summary of what it binds:

- **Drawing engine:** `diagram-design` (shared library `technical-references/SKILLS/diagram-design/`).
  No hand-drawn SVG outside it, no other chart library. Frozen `rcrc-svg-charts` figures stay as they are.
- **Rule 0:** grep this guide for a chart section before drawing — a governed chart palette wins.
- **Figure size is paper size.** Author figures on a `viewBox` **1000 units wide = the content
  width of the sheet** (178 mm portrait / 265 mm landscape), so in-figure type is set in real **points**.
  Minimum legible type **5.5 pt**. Never `device_scale_factor` below 1 or above 4.
- **Renderer decides the engine.** Chromium/PNG/DOCX -> `diagram-design`.
  **WeasyPrint -> `weasyprint-arabic-charts`** (WeasyPrint does not shape Arabic inside SVG `<text>`).
- **Gates before delivery:** `self_check.py`, `check_chart_palette.py`, `audit_rtl_layout.py`,
  `audit_rtl_render.py`, `check_text_fit.py`, `check_numerals.py` — then crop the PNG and read the
  labels by eye.
- **Paper:** A4, `@page { margin: 0 }`, margins live in `.page` padding, `.page` is a HARD height
  (never `min-height`), `overflow: hidden` so spill is visible.
- **Print contract:** `print-color-adjust: exact` is non-negotiable (without it backgrounds print
  white); `thead { display: table-header-group }`; `break-inside: avoid` on rows and atomic
  blocks but **never on `<table>`**.
- **Gate:** `python3 technical-references/_STYLES/_SHARED/audit_print_ready.py <doc.html> --format portrait`

Run it against this style's own output:
`python3 technical-references/_STYLES/_SHARED/audit_print_ready.py document.html --format portrait`


## How agents use this repo

When asked to produce a document for a Samaya project:

1. Check `projects/<project-name>/` for project-specific overrides
2. Fall back to `general/<type>/` for the base style guide
3. Use `templates/` for the starter file
4. Reference logos from `assets/logos/` by relative path

## Hosting

Published at `samaya-factory.com/style-guide/`. The live site is the reference implementation.
