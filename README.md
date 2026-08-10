# Samaya Document Style Guide

> نظام موحد لإنتاج الوثائق الهندسية — Unified document production system for Samaya Investment Technical Office

**Repository:** `github.com/sultandroid/samaya-doc-style-guide`  
**Hosted at:** `samaya-factory.com/style-guide/`  
**Last Updated:** 2026-08-01

---

## Structure

```
samaya-doc-style-guide/
├── general/                    # Style guides — shared across all projects
│   ├── docx/                   # .docx style guide (Samaya_Doc_Style_Guide_v1.0.md + samaya_doc_template.py)
│   ├── html-plan/              # A4 portrait HTML plans (Samaya-Formal-Plan-A4-Style-Guide.md)
│   ├── html-deck/              # A4 landscape HTML decks (Engineering-Deck-HTML-Style-Guide.md)
│   ├── rfi/                    # RFI/TQ formal letters (SAMAYA_RFI_HTML_STYLE_GUIDE.md + templates)
│   ├── cv/                     # CV submittal packs (samaya-cv-pk-SKILL.md)
│   ├── tokens.css              # Shared CSS design tokens
│   ├── style.css               # Shared CSS
│   └── index.html              # Style guide index / preview
│
├── projects/                   # Per-project templates & customisations
│   ├── aseer-museum/           # Aseer Regional Museum — project-specific overrides
│   ├── zamzam-museum/          # Zamzam Museum — project-specific overrides
│   ├── factory-profile/        # Samaya Factory Profile — booklet design system
│   └── factory-costing/        # Samaya Factory Costing & Pricing — commercial docs (BOQ/pricing/RFQ)
│
├── assets/
│   ├── logos/                  # Samaya + client logos (PNG/SVG)
│   └── fonts/                  # Self-hosted fonts (optional)
│
├── templates/                  # Ready-to-use templates
│   ├── docx-template/          # python-docx starter
│   ├── html-plan-template/     # A4 portrait HTML starter
│   └── html-deck-template/     # A4 landscape HTML starter
│
├── AGENTS.md                   # Agent instructions for this repo
└── README.md                   # This file
```

## How to use

### For a new project

1. Copy the relevant `general/` style guide into the project's own repo
2. Create a `projects/<project-name>/` folder here with project-specific overrides
3. Reference the template from `templates/` as the starting HTML

### For agents (AI)

Read `AGENTS.md` first. It defines how agents should use this repo.

## Style Guides Available

| Guide | Format | Use Case |
|-------|--------|----------|
| Doc Style Guide v1.0 | .docx (python-docx) | Engineering reports, submittals, method statements, meeting minutes |
| Formal Plan A4 Style Guide | HTML → PDF | Multi-page submittal plans (SMP, DMP, BEP, PQP, HSE Plan) |
| Engineering Deck Style Guide | HTML → PDF | Tender/management decks, executive presentations |
| RFI Style Guide | HTML → PDF | Formal TQ/RFI letters to consultant |
| CV Pack Style Guide | HTML → PDF | Key Personnel CV submittal packages |
| Factory Profile DESIGN.md | HTML → PDF | Samaya Factory Profile booklet (A4 landscape) |
| Factory Costing & Pricing | Excel/DOCX | BOQ tables, pricing workbooks, supplier comparison, RFQ forms |

## Colour Palette (General)

| Token | Hex | Use |
|-------|-----|-----|
| Navy (primary) | `#1E293B` | Headings, table headers, title text |
| Accent Red | `#B01E2F` | Logo, note boxes, revision marks |
| White | `#FFFFFF` | Page background |
| Dark Gray | `#334155` | Body text alternative |
| Medium Gray | `#64748B` | Metadata, captions |
| Light Gray | `#F1F5F9` | Table alternating rows |
| Border Gray | `#CBD5E1` | Table borders, rule lines |

## Typography (General)

| Role | Font | Size |
|------|------|------|
| Title (H1) | Calibri Bold | 18pt |
| Section (H2) | Calibri Bold | 14pt |
| Subsection (H3) | Calibri Bold | 12pt |
| Body | Calibri Regular | 11pt |
| Table Header | Calibri Bold | 9.5pt |
| Table Data | Calibri Regular | 9.5pt |
| Footer | Calibri Regular | 8pt |

## Hosting

This style guide is published at `samaya-factory.com/style-guide/` for live reference.
