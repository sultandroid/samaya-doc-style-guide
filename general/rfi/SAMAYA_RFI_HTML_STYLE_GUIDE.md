# Samaya RFI HTML Style Guide

> **Version:** 1.0  
> **Status:** Approved  
> **Effective:** 09-Jun-2026  
> **File:** `SAMAYA_RFI_HTML_STYLE_GUIDE.md`

---

## 1. Purpose

This guide defines the canonical HTML template for formal **Request for Information (RFI)** and **Technical Query (TQ)** documents issued by Samaya Technical Office to the Client / Engineer (CG) and the Ministry of Culture (MoC).

The format is:

- **RTL (Right-to-Left)** — Arabic primary, English secondary
- **Monochrome** — black, white, and grey only (no navy, gold, or brand colours)
- **A4 printable** — 210 mm × 297 mm with 12 mm margins
- **Bilingual** — every label, header, and block appears in Arabic and English

---

## 2. File Structure

```
samaya-rfi-style-guide/
├── README.md                           (this file)
├── assets/
│   ├── samaya.png                      Samaya logo
│   ├── cg.png                          CG / Consultant logo
│   ├── pmc_ace.png                     PMC / ACE logo
│   └── moc.png                         MoC / Client logo
└── templates/
    └── RFI_TEMPLATE.html               Reusable blank RFI form
```

When a formal RFI HTML is placed in a subcontractor `06_RFIs/` folder, logos are referenced via a relative path back up to the style guide:

```
../../../../../../_Style-Guides/samaya-rfi-style-guide/assets/samaya.png
```

---

## 3. When to Use This Format

| Situation | Format |
|-----------|--------|
| Formal TQ or RFI to CG/MoC regarding scope, design, or contract | **This template** (monochrome, RTL) |
| Internal Samaya design review or meeting minutes | Plain markdown or email |
| Informal clarification with subcontractor | Email or Aconex DS |
| Engineering deck or presentation | See _A4-print-template.html (navy/gold) |

---

## 4. Template Structure Breakdown

Each RFI HTML consists of:

### 4.1 Cover Sheet (First Page)

The cover sheet contains:

1. **doc-strip** — full-width bar at the very top with:
   - Document code (e.g. `MOC-MUS-ASE-1A0-TQ-0027`)
   - Arabic title (short)
   - Page number (always "Page 1 of X")
   - Revision letter
   - Date

2. **logo-strip** — a 4-column grid showing, left to right:
   - `samaya.png`
   - `cg.png`
   - `pmc_ace.png`
   - `moc.png`
   - Each logo is constrained to **10 mm height**, preserving aspect ratio.

3. **Cover Title Block** — large bilingual heading:
   - Arabic title (large `h1`)
   - English title (smaller `h1.en-sub`)
   - Document type badge (e.g. "RFI · طلب معلومات")

4. **meta-grid** — a 3-column grid of key-value pairs:
   - `From · من:` Samaya Technical Office
   - `To · إلى:` CG (Attn: ...)
   - `CC · نسخة:` ...
   - `Date · التاريخ:` ...
   - `Project · المشروع:` Aseer Regional Museum
   - `Subject · الموضوع:` ...

5. **dc-block** — Document Control block:
   - **Black header bar** with: "Document Control · التحكم بالوثيقة"
   - 5-column grid underneath:
     - Document Reference · مرجع الوثيقة
     - Revision · المراجعة
     - Date · التاريخ
     - Status · الحالة
     - Distribution · التوزيع

6. **qc-block** — QC Sign-Off block:
   - **Black header bar** with: "Quality Control · مراقبة الجودة"
   - 3-column grid:
     - Prepared By · أعدّه
     - Reviewed By · راجعه
     - Approved By · اعتمده
   - Each column has: name, title, and signature/date lines

### 4.2 Body Pages (Second Page Onwards)

Each body page contains:

1. **doc-strip** (same as cover, with updated "Page X of Y")
2. **Body content** — sections with:
   - Section `h2` headings (bilingual)
   - Paragraph text with bilingual labels
   - **callout** blocks for evidence
   - **data-table** for tabular information
   - Inline English text wrapped in `<span class="en-inline">`
3. **Page footer** — thin separator line, document code and date repeated

### 4.3 Page Numbering

Page numbers use CSS `@page` counters or JavaScript-rendered values. The `doc-strip` includes:

```
MOC-MUS-ASE-1A0-TQ-0027 · طلب توضيح — نطاق العمل · Page 1 of 3 · Rev A · 09-Jun-2026
```

---

## 5. CSS Block Reference

### 5.1 CSS Variables (`:root`)

```css
:root {
  --black:       #000000;
  --grey-900:    #1a1a1a;
  --grey-700:    #404040;
  --grey-500:    #6b7280;
  --grey-300:    #d1d5db;
  --grey-100:    #f3f4f6;
  --grey-50:     #f9fafb;
  --white:       #ffffff;
  --font-ar:     'Noto Naskh Arabic', 'Traditional Arabic', serif;
  --font-en:     'Carlito', 'Calibri', 'Segoe UI', sans-serif;
  --font-mono:   'Courier New', 'Consolas', monospace;
  --page-width:  210mm;
  --page-height: 297mm;
  --margin:      12mm;
}
```

### 5.2 `.sheet` — A4 Page Container

```css
.sheet {
  position: relative;
  width: var(--page-width);
  min-height: var(--page-height);
  padding: var(--margin);
  margin: 6mm auto;
  background: var(--white);
  color: var(--black);
  overflow: hidden;
  page-break-after: always;
  break-after: page;
}
.sheet:last-child { page-break-after: auto; break-after: auto; }
```

### 5.3 `.doc-strip` — Document Header Strip

Positioned at the top of every page. Displays document code, title, page number, revision, and date. Uses a bottom border to separate from content.

### 5.4 `.logo-strip` — Logo Bar

A CSS grid of 4 equal columns. Each column contains an `<img>` with `height: 10mm; width: auto;`.

### 5.5 `.meta-grid` — Metadata Key-Value Grid

3-column grid layout with `.k` (label, bold) and `.v` (value) classes. Labels appear in both Arabic and English.

### 5.6 `.dc-block` — Document Control Block

Consists of:
- A `.dc-header` div with black background, white text: "Document Control · التحكم بالو‍ثيقة"
- A `.dc-grid` with 5 columns (doc ref, revision, date, status, distribution)

### 5.7 `.qc-block` — Quality Control Sign-Off Block

Consists of:
- A `.qc-header` div with black background, white text: "Quality Control · مراقبة الجودة"
- A `.qc-grid` with 3 columns (prepared, reviewed, approved)

### 5.8 `.callout` — Evidence Callout Box

Used for quoting contractual evidence or highlighting questions:

```css
.callout {
  border-left: 4px solid var(--black);
  background: var(--grey-50);
  padding: 6px 10px;
  margin: 6px 0;
  font-size: 0.55rem;
  line-height: 1.5;
}
```

The `.callout-label` inside gives the evidence reference (e.g. "Evidence A · SOW §8.14").

### 5.9 `.data-table` — Tabular Data

```css
.data-table {
  width: 100%;
  border-collapse: collapse;
  margin: 6px 0;
  font-size: 0.55rem;
}
.data-table th {
  background: var(--black);
  color: var(--white);
  padding: 4px 6px;
  text-align: left;
  font-weight: 700;
  border: 1px solid var(--black);
}
.data-table td {
  padding: 3px 6px;
  border: 1px solid var(--grey-300);
  vertical-align: top;
}
```

### 5.10 `.en-inline` — Inline English in RTL Flow

```css
.en-inline {
  direction: ltr;
  unicode-bidi: embed;
  font-family: var(--font-en);
}
```

---

## 6. Logo Path Convention

When the RFI HTML file lives at a path like:

```
.../Subcontractors/08_Graphics_Contractor/06_RFIs/FORMAL_RFI_XXX.html
```

The relative path to the style guide assets is:

```
../../../../../../_Style-Guides/samaya-rfi-style-guide/assets/
```

Expanding:
- `06_RFIs/` → `06_RFIs/..` = `08_Graphics_Contractor/`
- `08_Graphics_Contractor/..` = `Subcontractors/`
- `Subcontractors/..` = `Aseer-Museum/`
- `Aseer-Museum/..` = `Bim Unit/`
- `Bim Unit/..` = `Technical Office/`
- `Technical Office/..` = `Samaya/`
- Then into `_Style-Guides/samaya-rfi-style-guide/assets/`

**Total: 6 levels up** from the `06_RFIs/` folder to reach `Samaya/`, then 2 levels down into assets.

---

## 7. Print CSS Rules

```css
@page {
  size: A4 portrait;
  margin: 0;
}

@media print {
  html, body {
    background: var(--white);
  }
  .sheet {
    margin: 0;
    box-shadow: none;
    page-break-after: always;
    break-after: page;
  }
  .sheet:last-child {
    page-break-after: auto;
    break-after: auto;
  }
  *, *::before, *::after {
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
    color-adjust: exact !important;
  }
  .no-print {
    display: none !important;
  }
}
```

---

## 8. Codified Example Structure

```html
<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
  <meta charset="UTF-8">
  <title>MOC-MUS-ASE-1A0-TQ-XXXX · RFI Title</title>
  <!-- Google Fonts: Noto Naskh Arabic + Carlito -->
  <style>
    /* All CSS as defined above */
  </style>
</head>
<body>

<!-- ===== COVER SHEET ===== -->
<div class="sheet">

  <!-- Document Strip -->
  <div class="doc-strip">
    <span class="doc-code">MOC-MUS-ASE-1A0-TQ-XXXX</span>
    <span class="doc-divider">·</span>
    <span class="doc-title-ar">العنوان العربي</span>
    <span class="doc-divider">·</span>
    <span class="doc-pagination">Page 1 of X</span>
    <span class="doc-divider">·</span>
    <span class="doc-rev">Rev A</span>
    <span class="doc-divider">·</span>
    <span class="doc-date">09-Jun-2026</span>
  </div>

  <!-- Logo Strip -->
  <div class="logo-strip">
    <img src="../../assets/samaya.png" alt="Samaya">
    <img src="../../assets/cg.png" alt="CG">
    <img src="../../assets/pmc_ace.png" alt="PMC ACE">
    <img src="../../assets/moc.png" alt="MoC">
  </div>

  <!-- Cover Title -->
  <div class="cover-title">
    <h1>العنوان العربي للوثيقة</h1>
    <h1 class="en-sub">English Document Title</h1>
    <div class="doc-badge">RFI · طلب معلومات</div>
  </div>

  <!-- Meta Grid -->
  <div class="meta-grid">
    <div><span class="k">From · من:</span><span class="v">Samaya Technical Office</span></div>
    <div><span class="k">To · إلى:</span><span class="v">CG (Attn: ...)</span></div>
    <div><span class="k">CC · نسخة:</span><span class="v">...</span></div>
    <div><span class="k">Date · التاريخ:</span><span class="v">09-Jun-2026</span></div>
    <div><span class="k">Project · المشروع:</span><span class="v">Aseer Regional Museum</span></div>
    <div><span class="k">Subject · الموضوع:</span><span class="v">...</span></div>
  </div>

  <!-- Document Control Block -->
  <div class="dc-block">
    <div class="dc-header">Document Control · التحكم بالوثيقة</div>
    <div class="dc-grid">
      <div><span class="k">Document Ref · مرجع الوثيقة</span><span class="v">MOC-MUS-ASE-...</span></div>
      <div><span class="k">Revision · المراجعة</span><span class="v">A</span></div>
      <div><span class="k">Date · التاريخ</span><span class="v">09-Jun-2026</span></div>
      <div><span class="k">Status · الحالة</span><span class="v">For Information</span></div>
      <div><span class="k">Distribution · التوزيع</span><span class="v">CG, MoC, PMC</span></div>
    </div>
  </div>

  <!-- QC Block -->
  <div class="qc-block">
    <div class="qc-header">Quality Control · مراقبة الجودة</div>
    <div class="qc-grid">
      <div>
        <div class="k">Prepared By · أعدّه</div>
        <div class="qc-name">_________________________</div>
        <div class="qc-title">Technical Office / BIM</div>
        <div class="qc-sign">Signature: ___________ Date: ___</div>
      </div>
      <div>
        <div class="k">Reviewed By · راجعه</div>
        <div class="qc-name">_________________________</div>
        <div class="qc-title">Project Manager</div>
        <div class="qc-sign">Signature: ___________ Date: ___</div>
      </div>
      <div>
        <div class="k">Approved By · اعتمده</div>
        <div class="qc-name">_________________________</div>
        <div class="qc-title">Projects Director</div>
        <div class="qc-sign">Signature: ___________ Date: ___</div>
      </div>
    </div>
  </div>

</div>

<!-- ===== BODY PAGE(S) ===== -->
<div class="sheet">
  <div class="doc-strip">...</div>
  <!-- Content sections with .callout, .data-table, etc. -->
</div>

</body>
</html>
```

---

## 9. Typography Notes

- **Arabic body text:** Use `Noto Naskh Arabic` at 16–18px (0.6–0.7rem on the page).
- **English body text:** Use `Carlito` at the same size, wrapped in `<span class="en-inline">`.
- **Headings:** Arabic headings use `Noto Naskh Arabic` at 700 weight; English sub-headings use `Carlito`.
- **Code / file references:** Use `<code>` styled with `font-family: var(--font-mono)` and light grey background.
- **Font loading:** Always preload Google Fonts with `display=swap` to avoid render blocking.

---

## 10. Common Patterns

### Evidence Callout

```html
<div class="callout">
  <div class="callout-label">Evidence A · SOW §8.14</div>
  <div class="callout-body">
    <span class="en-inline">"Contractor is responsible for development of artwork for graphics..."</span>
  </div>
</div>
```

### Bilingual Section Heading

```html
<h2>
  <span class="ar">١. عنوان القسم</span>
  <span class="en-inline">1. Section Title</span>
</h2>
```

### Data Table

```html
<table class="data-table">
  <thead>
    <tr>
      <th>#</th>
      <th>Arabic Header · English Header</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><span class="en-inline">Content here</span></td>
    </tr>
  </tbody>
</table>
```

### Inline Code

```html
<code>FOLDER/FILE_NAME.md</code>
```

---

## 11. Revision History

| Rev | Date | Description | Author |
|-----|------|-------------|--------|
| A | 09-Jun-2026 | Initial release | Samaya Technical Office / BIM Unit |
