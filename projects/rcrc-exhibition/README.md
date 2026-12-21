# RCRC Exhibition — Style Guide Overrides

**Project:** RCRC Experience Exhibition — *Riyadh: From Memory to Vision* · *الرياض: من الذاكرة إلى الرؤية*
**Project code:** `RCRC-EXH`
**Base guides:** `general/docx/` (letters, MoMs, MS/ITP, NCR templates) · `general/html-plan/` (methodology family)
**Status:** Active — tender closed 30 Nov 2026, execution from 01 Dec 2026
**Project repo:** `github.com/sultandroid/RCRC-EXH` (local: `~/RCRC-Exhibition-Proposal`)
**Source:** RCRC-EXH `00_PROJECT/PROJECT_CARD.md`, `00_PROJECT/STYLE-GUIDE.md`, `12_OPERATIONS/templates/SAMAYA-DOC-STYLE.md` (16 Dec 2026)

## Parties

| Role | Party | Logo |
|------|-------|------|
| Client | Royal Commission for Riyadh City (RCRC) · الهيئة الملكية لمدينة الرياض | `rcrc-logo.png` |
| Contractor | Samaya Investment Co. · شركة سمايا الاستثمارية | `samaya-logo-trans.png` |
| Exhibition designer (tender design) | Boris Micka Associates (BMA) | `bma-logo.png` |

> **Rule 4 (no company names in deliverables):** the design lead is written by role only —
> `المصمم السينوغرافي` / *Scenographic Designer*; the lighting specialist is
> `أخصائي الإضاءة` / *Lighting Specialist*. The only exception is the addressee and signature lines of
> scope-of-work documents. The BMA logo is for title blocks and internal use, not the methodology covers.

## Logos

| Logo | File | Pixels | Use |
|------|------|--------|-----|
| RCRC | `assets/logos/rcrc-logo.png` | 900 × 196 RGB (opaque white) | Cover, header strip, CAD title blocks — light backgrounds only |
| Samaya | `assets/logos/samaya-logo-trans.png` | 1885 × 621 RGBA | Cover, header strip, CAD title blocks |
| BMA | `assets/logos/bma-logo.png` | 900 × 72 RGB (opaque white) | CAD title blocks — light backgrounds only |

- Header strip on RCRC-EXH carries **Samaya + RCRC** logos.
- HTML masters embed logos as `data:image/png;base64,…`. Never leave a `src="DATAURI"` placeholder —
  the logo silently disappears and the cover band shifts.
- SHA-256 (match the project Drive copies): RCRC `3920c695…2a4723ace5` · BMA `bd1cf6ae…f390ec1f77` ·
  Samaya `b2cd5e6f…80fbde7e`.

## Document codes

| Prefix | Use |
|--------|-----|
| `RCRC-EXH-<TYPE>-NNN` | Project documents (e.g. `RCRC-EXH-DMP-001`, `-HSE-001`, `-QLT-001`, `-CONT-001`) |
| `SMP-RCRC-<TYPE>-NNN` | Samaya-issued tender docs (`SMP-RCRC-TP-AR-001`, `SMP-RCRC-EXM-001`) |
| `RCRC-EXH-TPL-001…008` | Controlled `.docx` templates (plan, submittal cover, RFI, letter, MoM, MS/ITP, MIR/WIR/FAT, NCR) |
| `RCRC-EXH-XLS-001…004` | Excel registers and trackers |
| `RCRC-EXH-TB-A0…A4` | AutoCAD title blocks (Aseer title block basis, bilingual AR/EN) |

## Overrides vs the general guide

### Language and layout
- **Arabic-first** submission family; Arabic text right-aligned RTL without exception.
- Tables are **16.5 cm** wide (= general docx text width).
- Arabic text **never** inside SVG `<text>` — it renders character-reversed in PDF. Build charts in HTML/CSS.
- `.pg-footer .ctx` needs `direction:rtl; unicode-bidi:isolate`.
- Footer marker: methodology `صفحة N / M` · Arabic SOW `صفحة 02` · English SOW `PAGE 02`.

### Fixed skeleton (every methodology document)
1. **Cover** — Samaya logo, client name, project title, `DATE / REV / STATUS`. Status and date must equal the control page.
2. **Document control** — four blocks, in order:
   `بيانات الوثيقة · DOCUMENT DATA` → `سجل المراجعات · REVISION HISTORY` →
   `توزيع الوثيقة · DOCUMENT DISTRIBUTION` → `اعتماد الوثيقة · DOCUMENT APPROVAL`.
   - Data fields, in order: `المرجع` · `العنوان` · `المراجعة` · `الحالة` · `التاريخ` · `التصنيف` · `اللغة` · `المشروع` · `النطاق المكاني` · `الوثائق المرتبطة`.
   - Approval: three rows `إعداد` / `مراجعة` / `اعتماد`, empty signature column.
- Canonical markup: `doc-ctrl-grid` (`label` / `value`), `strip-hdr`, `info-box`.
  **Retired:** `strip-grid`, `strip-tag`, `banner`.
- One revision number (header, cover, control page, footer) and one date (cover, control page).

### RACI
Every methodology carries a RACI matrix. Marks are plain bold letters, **no boxes**; only `R` is high-contrast.

### Sign-off names
| Role | Name |
|------|------|
| Project Director — المدير التنفيذي للمشروع | Eng. Adel Darwish |
| Project Manager — مدير المشروع | Eng. Ahmed Salah |
| BIM Manager | Eng. Ali Abdelrahman |

Project Director and Project Manager are two distinct rows — never merge them.

### Content rules
- No internal notes or drafting commentary in submissions; write `القسم 10.2`, never `ق/10.2` or `§10.2`.
- Pre-award documents are **methodologies** (`منهجية`), not plans; detailed plans are dated `بعد الترسية`.
- One owner document per topic; others cross-reference (see RCRC-EXH `00_PROJECT/STYLE-GUIDE.md` Rule 5).

## QC before commit / publish
Run the project QC script (`tools/qc_family.py` in RCRC-EXH): logos placed on every cover, footer on every
sheet from sheet 2, no body text past the footer, no `DATAURI` placeholder, sheet count matches footers.
Non-zero exit = do not commit, do not publish.
