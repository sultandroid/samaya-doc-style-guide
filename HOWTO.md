# Samaya Document Style Guide — How to Use

For technical documents, costing and profile booklets issued by Samaya Factory, use the [Samaya Factory style guide](https://github.com/sultandroid/samaya-factory-doc-style-guide).

> **نظام موحد لإنتاج الوثائق الهندسية** — Every project repo inherits its style from here.

## Architecture

```
samaya-doc-style-guide/          ← هذا الريبو (canonical source)
├── general/                     ← Style guides مشتركة لكل المشاريع
│   ├── docx/                    ← .docx (Calibri Navy/Red — A4 portrait)
│   ├── html-plan/               ← A4 portrait plans (Montserrat/Inter — Navy/Sky/Green)
│   ├── html-deck/               ← A4 landscape decks (Inter/Menlo — Navy/Sky/Green)
│   ├── rfi/                     ← RFI/TQ letters
│   └── cv/                      ← CV packs
│
├── projects/                    ← Per-project overrides
│   ├── aseer-museum/            ← Aseer Regional Museum
│   ├── zamzam-museum/           ← Zamzam Museum
│   └── rcrc-exhibition/         ← RCRC Exhibition (Riyadh: From Memory to Vision)
│
├── assets/logos/                ← Canonical logos (Samaya + clients)
└── templates/                   ← Starter files
```

## How a project inherits its style

### 1. Every project repo has a `_Style-Guides/` folder

```
aseer-museum-pm/
├── _Style-Guides/
│   ├── README.md                ← points to samaya-doc-style-guide
│   └── project-overrides.md     ← project-specific overrides only
```

### 2. The `_Style-Guides/README.md` references this repo

```markdown
# Style Guide Reference

This project uses the **Samaya Document Style Guide**:
- **Repo:** `github.com/sultandroid/samaya-doc-style-guide`
- **Live:** `samaya-factory.com/style-guide/`
- **Project overrides:** `projects/aseer-museum/`

## How to produce a document

1. Read `general/<type>/` for the base style guide
2. Read `projects/<project-name>/` for project-specific overrides
3. Use `templates/` for the starter file
4. Reference logos from `assets/logos/` by relative path
```

### 3. The `projects/<name>/README.md` contains only overrides

Each project folder has:
- `README.md` — what's different from the general guide
- Any project-specific CSS, tokens, or template modifications

## Document types and which guide to use

| You need… | Use this guide | Template |
|-----------|---------------|----------|
| Engineering report (.docx) | `general/docx/` | `samaya_doc_template.py` |
| Submittal plan (HTML→PDF) | `general/html-plan/` | `_A4-print-template.html` |
| Management deck (HTML→PDF) | `general/html-deck/` | — |
| RFI / TQ letter (HTML→PDF) | `general/rfi/` | `RFI_TEMPLATE.html` |
| CV submittal pack | `general/cv/` | — |

## How to add a new project

```bash
mkdir -p projects/<project-name>/
cat > projects/<project-name>/README.md << 'EOF'
# <Project Name> — Style Guide Overrides

**Base Guide:** `general/<type>/`
**Status:** Active

## Overrides
- (list what's different)
EOF
```

## Logos

All canonical logos in `assets/logos/`. Reference by relative path:
- `samaya-logo-trans.png` — Samaya (transparent, for light backgrounds)
- `samaya-logo.png` — Samaya (for dark backgrounds)
- `samaya-logo-light.png` — Samaya (light/opaque background)
- `moc-logo.png` — Ministry of Culture
- `cg-logo-trans.png` — Consultant CG
- `pmc-logo-trans.png` — PMC ACE
- `nrs-logo-trans.png` — NRS
- `rcrc-logo.png` — RCRC, Royal Commission for Riyadh City (900×196, opaque white — light backgrounds only)
- `bma-logo.png` — BMA, Boris Micka Associates (900×72, opaque white — light backgrounds only)
