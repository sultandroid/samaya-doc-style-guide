---
name: samaya-cv-pk
description: Build, revise, or clean Samaya Key Personnel CV Submittal Packs and apply the CV Pack visual style to other A4-portrait documents (PEP, reports, plans). Use for "CV PK Submittal", "key personnel pack", or "restyle this doc in the CV Pack format". Output is A4-portrait print-ready HTML.
---

# Samaya CV Pack — Key Personnel Submittal & Style System

End-to-end procedure for building or revising Key Personnel CV Submittal Packs (Site / BIM / Sustainability / future teams), and for applying the same visual style to other A4-portrait documents (PEP, BEP, reports, plans). Pattern hardened over many iterations in May 2026 — **do not re-invent**.

## Reference implementations

| Pack | Doc code | Reference file | Pages |
|---|---|---|---|
| Samaya Team (site) | `ASR-SAM-KP-CV-PACK-SITE-001` | `Docs/09_Registers/Key_Personnel_Register/CVs/_archive/HTML/ASR-SAM-KP-CV-PACK-SITE-001-ATS.html` | 22 |
| BIM Unit | `ASR-SAM-KP-CV-PACK-BIM-001` | `Docs/09_Registers/Key_Personnel_Register/CVs/_archive/HTML/ASR-SAM-KP-CV-PACK-BIM-001.html` | 18 |
| Sustainability | `ASR-SAM-KP-CV-PACK-SUST-001` | `Docs/09_Registers/Key_Personnel_Register/CVs/_archive/HTML/ASR-SAM-KP-CV-PACK-SUST-001.html` | 5 |
| PEP (Al Faw) | `ALF-PEP-001` | `[project]/08_Schedules/00_Master Program/PEP_PROJECT_EXECUTION_PLAN.rev03.html` | 14 |

When building a new pack, **read the most recent template first** and adapt page by page.

## When to use

- "Build / make / draft a CV pack for the X team"
- "CV PK Submittal" / "Key Personnel pack" / "submittal for the consultant"
- "Add / remove / replace candidate Y on the X pack"
- "Restyle / restructure / apply CV Pack style to [document]"
- "Split / compact / fix overflow on candidate Z"
- Any reference to `ASR-SAM-KP-CV-PACK-*` or restyling any A4-portrait doc

**Do not** use for: tender decks (use `samaya-bilingual-tender-deck`), landscape documents, individual standalone CVs.

## 1. Filename + doc-code convention

| Team | Doc code | Cover hero title | PDF deliverable lives in |
|---|---|---|---|
| Samaya (Site) Team | `ASR-SAM-KP-CV-PACK-SITE-001` | "Samaya Team" | `Samaya Team/` |
| BIM Unit | `ASR-SAM-KP-CV-PACK-BIM-001` | "Samaya BIM Unit" | `BIm Team/` |
| Sustainability | `ASR-SAM-KP-CV-PACK-SUST-001` | "Samaya Sustainability" | `Sustainability Team/` |
| Future | `ASR-SAM-KP-CV-PACK-<TEAM>-001` | "Samaya <Team>" | `<Team> Team/` |

**Drop "-ATS" / "· ATS" from filename and `<title>` tag** at finalization. ATS was an internal stream marker; consultant-facing deliverables don't broadcast it.

## 2. Cover structure (2 sheets)

**Sheet 1 — Title + Document Control + QC Sign-Off**
- `doc-strip`: `<Team title> · Key Personnel CV Submittal Pack · <doc-code> · Page 01 of NN · Rev NN · YYYY-MM-DD`
- 4-cell `logo-strip` (MoC · ACE PMC · CG · Samaya — verbatim across all sheets)
- Centered hero: small uppercase strap "Project Key Personnel — CV Submission Pack" → H1 "Samaya <Team>" (28pt bold) → "Aseer Regional Museum · Project 3092" (16pt)
- 6-cell `meta-grid` (Project / Contract · Submitted to · Issued by · Reference · Doc No · Status)
- Document Control + QC Sign-Off blocks (Prepared by Sultan · Reviewed by Medhat · Approved by Adel Darwish)

**Sheet 2 — Table of Contents** (no `logo-strip` — saves vertical space)
- `h2`: "Table of Contents — Personnel Summary by Project Role"
- 4-column table: # · Name · Project Role + cert chips · Page (right-aligned)
- Halftone-bar section dividers for buckets ("Site Team — Field Execution", "Technical Office", "BIM Unit", etc.)
- Page ranges for split CVs (e.g., `p. 03–04`)

## 3. Per-candidate CV section structure

```html
<!-- ================= CV NN · NAME ================= -->
<div class="sheet">
  <div class="doc-strip">ASR-SAM-KP-CV-PACK-<TEAM>-001 · CV NN of N · Eng. Name · Role · Rev NN · YYYY-MM-DD</div>
  <div class="logo-strip"> [4 cells, verbatim] </div>
  <h1>Full Name</h1>
  <div class="headline">Role · Key qualifications</div>
  <div class="contact"> [4-5 spans: phone · email · location · years · cert] </div>
  <h2>Professional Summary</h2><p>...</p>
  <h2 class="mission-brief">Aseer Regional Museum · Mission Brief</h2>
  <p><b>Role — Samaya Team.</b> Reports to ...</p>
  <h2>Aseer Coordination Scope</h2><ul>... 4-6 bullets ...</ul>
  <h2>Core Competencies</h2><div class="skills">... 8-12 spans ...</div>
  <h2>Technical Skills &amp; Software</h2><p>...</p>
  <h2>Professional Experience</h2>
  <div class="exp-block"> ... </div> ...
  <h2>Education</h2><div class="edu-row">...</div>
  <h2>Certifications</h2><div class="edu-row">...</div>
  <h2>Languages</h2><p>...</p>
</div>
```

## 4. CSS variants & print conventions

### 4a. Standard CV Pack CSS (for CV packs, low-density content)

- Body: `9.75pt` / `line-height: 1.32` / `Calibri, Carlito, Arial, Helvetica`
- `.sheet`: `padding: 14mm 18mm`
- `.sheet.cover`: `padding: 12mm 16mm`
- h1: `22pt`, h2: `10pt`, table: `8.5pt`

### 4b. Compact variant (for dense docs like PEP, reports, heavy tables)

Use when content is dense or many pages (like restyling a 14-page PEP). Reduces ~25% of vertical space:

- Body: `8pt` / `line-height: 1.25`
- `.sheet`: `padding: 11mm 14mm`
- `.sheet.cover`: `padding: 10mm 14mm`
- h1: `13pt`, h2: `8.5pt`, h3: `8pt`, table: `7.5pt`
- All margins/spacing ~40% tighter than standard
- `.page-footer`: `height: 7mm` (was 10mm)

### 4c. Shared print rules (both variants)

- `@page { size: A4 portrait; margin: 0; }` — **use keyword `A4`** not numeric `210mm 297mm` (Chrome flags numeric as "Custom" in print preview)
- `.sheet`: `width: 210mm; min-height: 297mm; max-height: 297mm; overflow: hidden; page-break-after: always;`
- `page-break-inside: avoid` on `.exp-block`, `.meta-grid`, `.dc-block`, `.qc-block`, `.skills`, `.edu-row`, summary table rows
- `page-break-after: avoid` on h1, h2
- `@media print`: strip margin/shadow, lock sheet dimensions with `!important`
- Monochrome: all colors are grayscale (`--ink: #000; --muted: #555; --tint: #f5f5f5;`)

### 4d. Logo strip options

**4-cell grid** (CV Pack default — MoC · ACE PMC · CG · Samaya):
```html
<div class="logo-strip" style="display:grid;grid-template-columns:repeat(4,1fr);gap:4mm;align-items:center;padding:1mm 0 2mm;margin-bottom:3mm;border-bottom:0.6pt solid #000;">
  <div class="cell">...</div>
  ...
</div>
```

**Single-brand** (for PEP/reports where one entity owns the document):
```html
<div class="logo-strip" style="text-align:center;padding:1mm 0 2mm;margin-bottom:2mm;border-bottom:0.6pt solid #000;">
  <div style="font-size:12pt;font-weight:700;">مقتنى للمشاريع</div>
  <div style="font-size:8pt;font-weight:600;letter-spacing:0.08em;text-transform:uppercase;color:#555;">Maqtana for Projects</div>
</div>
```

### 4e. RTL / Arabic adaptation

When applying to Arabic/RTL documents:

- `<html lang="ar" dir="rtl">` on root
- `.doc-strip`: add `text-align: right; direction: rtl;`
- `h1, h2, h3`: add `text-align: right;`, use `Tajawal` as primary font before Calibri
- `p, ul, .alert, .note-box, .meta-grid, .dc-block, .qc-block, .page-footer`: `direction: rtl;`
- `li`: `padding-right` instead of `padding-left`, `right` instead of `left` for `::before`
- Font stack: `'Tajawal','Calibri','Carlito','Arial','Helvetica',sans-serif`
- `.en, .en-term, .num`: keep `direction: ltr; unicode-bidi: isolate;` for inline English/numbers
- `.two-col`: add `direction: rtl;`

## 5. Density & overflow management

### 5a. Content density check

Per-sheet byte size > **6.5 KB** (CV) or **unable to fit** on preview = overflow risk.

For dense pages, use the compact CSS variant (§4b). If still overflowing, split.

### 5b. Manual split at heading

For CV packs: split at `<h2>Professional Experience</h2>` into Part 1 + Part 2.

**Part 2+ slim continuation header** (no full `h1`/contact rebuild):
```html
<div style="display:flex;justify-content:space-between;align-items:baseline;padding-bottom:1.5mm;margin-bottom:4mm;border-bottom:0.6pt solid #000;">
  <div style="font-size:12pt;font-weight:700;">FULL NAME <span style="font-weight:400;color:#595959;">— ROLE</span></div>
  <div style="font-size:8.5pt;font-weight:600;letter-spacing:0.06em;text-transform:uppercase;color:#595959;">Continued · Part N of M</div>
</div>
```

Doc-strip on split sheets: `· Part N of M ·` before `· Rev NN ·`.

### 5c. Auto-paginate script (runtime splitting)

For any document, embed this script before `</body>` to auto-split overflowing pages at load:

```html
<script>
(function autoPaginate() {
  function splitOne(sheet) {
    if (sheet.classList.contains('cover')) return false;
    if (sheet.scrollHeight <= sheet.clientHeight + 1) return false;
    var limit = sheet.clientHeight - parseFloat(getComputedStyle(sheet).paddingBottom);
    var ds = sheet.querySelector(':scope > .doc-strip');
    var ls = sheet.querySelector(':scope > .logo-strip');
    var ftr = sheet.querySelector(':scope > .page-footer');
    var movable = [].filter.call(sheet.children, function(el) {
      return el !== ftr && el !== ds && el !== ls;
    });
    var cutIdx = -1;
    for (var i = 0; i < movable.length; i++) {
      if (movable[i].offsetTop + movable[i].offsetHeight > limit) { cutIdx = i; break; }
    }
    if (cutIdx <= 0) return false;
    var cont = document.createElement('section');
    cont.className = 'sheet';
    cont.dataset.continued = '1';
    if (ds) { var dsc = ds.cloneNode(true); dsc.textContent += ' · تابع'; cont.appendChild(dsc); }
    if (ls) cont.appendChild(ls.cloneNode(true));
    for (var j = cutIdx; j < movable.length; j++) cont.appendChild(movable[j]);
    if (ftr) { var fc = ftr.cloneNode(true); fc.querySelector('span:last-child').textContent += ' · CONT.'; cont.appendChild(fc); }
    sheet.parentNode.insertBefore(cont, sheet.nextSibling);
    return true;
  }
  function renumber() {
    var sheets = document.querySelectorAll('.sheet');
    sheets.forEach(function(p, i) {
      var last = p.querySelector(':scope > .page-footer span:last-child');
      if (last && /\u0635\u0641\u062D\u0629/.test(last.textContent))
        last.textContent = String(i+1).padStart(2,'0') + ' \u0645\u0646 ' + String(sheets.length).padStart(2,'0');
    });
  }
  function run() {
    for (var pass = 0; pass < 30; pass++) {
      var changed = false;
      document.querySelectorAll('.sheet').forEach(function(p) { if (splitOne(p)) changed = true; });
      if (!changed) break;
    }
    renumber();
  }
  if (document.readyState === 'complete') setTimeout(run, 60);
  else window.addEventListener('load', function() { setTimeout(run, 200); });
})();
</script>
```

### 5d. Strategy — compact first, split as fallback

1. Always start with the **compact variant** (§4b) for content-heavy docs
2. If still overflowing, the auto-paginate script handles it at runtime
3. Avoid manual splitting unless the split point aesthetic matters (CV candidate boundaries)

## 6. Email convention

- Pattern: `firstname.lastname@samayainvest.com` (placeholder when unverified)
- **Verified Samaya emails (confirmed against project archive):**
  - Sultan → `sultan@samayainvest.com`
  - Ali Abdelrahman Mostafa → `ali.abdelrahman@samayainvest.com`
  - Hani Alghamdi → `h.alghamdi@samayainvest.com`
  - Mohamed Samir → `m.samir@samayainvest.com`
  - Mohammed Hakami → `m.hakami@samayainvest.com`
  - Mohammed El-Shaikh → `Elshaikh@samayainvest.com`
  - Mohamed Mostafa Kamel Taha → `m.mustafa@samayainvest.com`
- For unverified: use the pattern + flag in user response for HR to verify against Outlook GAL before submission.
- Always grep `Email_Archive/` and `.eml`/`.html` files in the project for `@samayainvest.com` before fabricating — many real addresses are recoverable.

## 7. Folder cleanup at finalization (consolidated archive pattern)

```
Docs/09_Registers/Key_Personnel_Register/CVs/
├── BIm Team/                       (PDF deliverable only)
├── Samaya Team/                    (PDF deliverable only · site team merged here)
├── Sustainability Team/            (PDF deliverable only)
└── _archive/
    ├── HTML/                       (all source HTMLs)
    ├── Sources/{BIM Team, Samaya Team, Site Team, Sustainability Team}/
    ├── _assets/logos/              (MoC · PMC ACE · CG · Samaya)
    └── superseded/                 (removed candidates' CVs, e.g. Sajid Barey)
```

**Cleanup steps after pack PDF is exported:**
1. Keep only the printed PDF in `<Team>/` folder
2. Move HTML → `_archive/HTML/`
3. Move source PDFs + `.pdf.md` / `.docx.md` caches → `_archive/Sources/<Team>/`
4. Move `_assets/` to `_archive/_assets/` if not already there
5. HTML asset paths must be `../_assets/logos/*.png` (works because HTML at `_archive/HTML/` → `../` = `_archive/` → `_assets/` ✓)
6. Reversible (move, not delete) — never delete sources
7. When pruning: safe to delete superseded pack PDFs, old prototype HTMLs, sample/draft files. Keep current HTMLs, source CVs, `_assets`, removed-candidate CVs.

## 8. Workflow when user asks for a new pack

1. **Identify team** + candidates from the source CV folder
2. **Cache each source PDF as `.pdf.md` sibling** per [[feedback-pdf-to-md-cache]] (or `<file>.docx.md` for .docx; convert .docx via `textutil -convert txt`)
3. **Fan out parallel agents** per [[feedback-default-to-parallel-subagents]] — one agent per pair of candidates. Brief them with the latest pack file as template reference.
4. **Bootstrap pack file** from most recent template — swap doc codes (`SITE` → `BIM` / `SUST` / etc.), update cover hero ("Samaya <Team>"), build TOC tbody with stubs
5. **Assemble** — when agents return, replace stubs with real HTML (use Python's `html.unescape()` if agents returned escaped HTML)
6. **Audit per-sheet byte sizes**; split any > 6.5 KB at Professional Experience
7. **Update TOC** with page ranges for split CVs, page counters (Page NN of NN), Contents bar
8. **Email verification** — grep project for `@samayainvest.com` addresses; flag unverified for HR
9. **Clean folder** — apply the consolidated archive pattern (step 7 above)
10. **Open the HTML** in browser only on user's explicit request (per [[feedback-no-auto-open-browser]])

## 9. Editorial rules — non-negotiable

- No banned phrases per [[feedback-no-diff-narrative]]: "unchanged" / "now…" / "previously…"
- **No approval-status claims** ("MoC-Approved" / "Tier 1 verified") — pack is **for review**. Lead with credentials (PhD · SCE Member · ISO 19650 · 35+ yrs) not approval state.
- No SAR / per-line prices per [[feedback-no-sar-in-decks]]
- No internal-review language per [[feedback-no-internal-in-client-subs]] — no PD/CR/CG comment-ID chips, closure footers, Rev-to-Rev diff
- Submittal voice — third person, addressed to CG, never "you" per [[feedback-submittal-voice]]
- Plain English in resp / disposition cells per [[feedback-plain-english-dispositions]]

## 10. Aseer role chain (Mission Brief reporting lines)

- **Project Manager:** TBD (Sajid Barey removed 2026-05-20)
- **Project Director (Acting):** Eng. Adel Darwish
- **Technical Manager:** Eng. Mohamed Sultan Abbas Essa (Samaya Tech Office)
- **Senior Architect · BIM Authoring Lead:** Eng. Ali Abdelrahman Mostafa (Samaya HQ Tech Office)
- **BIM Manager:** Dr. Waleed Abdelmabood Salah (Samaya BIM Unit · Aseer project)
- **Construction Manager:** Eng. Mohamed Samir (was "Fit Out Manager")
- **Senior Mechanical Engineer:** Eng. Amr Ahmed (was "MEP Manager")
- **QA/QC Manager:** Eng. Abd Elmohaymen Medhat
- **HSSE Lead:** Eng. Muhammad Ahmed
- **Planning Engineer:** Eng. Mohammed El-Shaikh
- **Procurement Officer:** Hani Ahmad Alghamdi
- **Document Controller:** Eng. Hesham Abd Elhameed Ezzat (Aconex workflow lead)
- **Lead Electrical Engineer:** Eng. Abdallah Omer
- **Electrical Engineer:** Eng. Mohammed Hakami
- **Mechanical Engineer (Tech Office):** Eng. Mohamed Mostafa Kamel Taha
- **Sustainability Lead:** Dr. Ehab Ibrahim Foda (authors Sustainability Strategy per ER Mostadam / SBC 1001)

## 11. Current pack state index

See the project memory `project-aseer-kp-packs-state` for the live roster, page counts, and verified-email/HR-followup tracking across all 3 packs.
