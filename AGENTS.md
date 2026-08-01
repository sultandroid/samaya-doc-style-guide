# Samaya Document Style Guide — Agent Instructions

> Applies to all AI agents (Hermes, Kimi, Codex, Claude, pi) working on this repo.

## Purpose

This repo is the **canonical source of truth** for all Samaya document formatting. Every project repo (`aseer-museum-pm`, `samaya-profile`, etc.) references this repo for its style guide. Do not duplicate style rules in project repos — reference the path here.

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

## How agents use this repo

When asked to produce a document for a Samaya project:

1. Check `projects/<project-name>/` for project-specific overrides
2. Fall back to `general/<type>/` for the base style guide
3. Use `templates/` for the starter file
4. Reference logos from `assets/logos/` by relative path

## Hosting

Published at `samaya-factory.com/style-guide/`. The live site is the reference implementation.
