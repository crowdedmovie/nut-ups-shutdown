---
name: write-clean-report
description: "Create, assemble or redesign professional audit reports, information security policies (PSSI), technical documentation, SLA catalogs, continuity and recovery plans (PCA/PRA), or executive summaries. Produce a restrained Word-style PDF via HTML/CSS @page and headless Chromium, an editable native DOCX via python-docx, or both. Use IBM Plex Sans, the Carbon and Anthracite palette, automated checks and page-by-page review for PDFs and renderable DOCX files."
disable-model-invocation: true
---

# Professional reports in a restrained Word style (PDF and DOCX)

Turn Markdown and optional SVG diagrams into reports suitable for screen reading and A4 printing. Follow the understated, timeless style of an ISO or ANSSI audit report or a consulting firm's Word document. Avoid visual conventions associated with AI-generated content.

## 1. Prerequisites and inputs

### Tools

- **Python 3** for HTML and DOCX generation, language-specific typography and automated checks.
- **PDF** requires a local headless Chromium browser (Brave, Google Chrome or Microsoft Edge) with CSS `@page` support for `@bottom-left`, `@bottom-right`, `counter(page)`, `counter(pages)` and named landscape pages.
- **DOCX** requires `python-docx` for native OOXML generation. Never convert PDF or HTML to Word.
- **IBM Plex Sans** from Google Fonts for PDF (`wght@400;500;600;700` plus italics at `400;600`). Check local availability for DOCX in step 2B.
- **PNG rendering** for visual review via `pdftoppm` (Poppler), `pypdfium2` or `PyMuPDF` (`fitz`).

Before generation, check which tools are available for the requested formats. For DOCX previews, prefer working Microsoft Word automation, then headless LibreOffice. Skip missing or known-broken tools. Neither office suite is required to produce DOCX.

### Inputs

Ask a brief question before generation if missing information would materially affect the result.

1. Choose **PDF** by default, **DOCX** for editing, or **PDF + DOCX** for a finished PDF and a native Word file for later edits.
2. Collect one or more Markdown files or a structured brief, plus any `.svg` diagrams for full-page appendices.
3. Gather the cover details.
   - Organization or client, kicker, main title and subtitle.
   - Reference and version (e.g. `REF-01 - v1.0`), classification (e.g. `Internal use` or `Confidential`) and recipients.
   - Author or full anonymity. For anonymous policies or client documents, establish a list of forbidden terms for automated checks, including references to schools, training, candidates, instructors and exams.
4. Confirm the number of separate documents and any strict page limits, such as `15-20 pages` or `≤ 20 pages excluding appendices`.
5. Use **Carbon and Anthracite** by default or **Dark Steel** on explicit request.

## 2. Mandatory formatting rules

Check the content and styles against all eight rules before generation.

1. Use only ASCII hyphens (`-`). Remove em dashes (`—`, U+2014) and en dashes (`–`, U+2013) from headings, body text, tables, footers and diagrams.
2. Keep the design plain.
   - Omit icons, emoji and pictograms from headings, lists and tables.
   - Avoid colored boxes, callouts, drop shadows, tinted note backgrounds and colored vertical bars on quotations or blocks (`border-left`).
   - Omit badges, pills and chips. Render inline Markdown code as ordinary text without shading or borders.
3. Remove horizontal separators, including `<hr>`, rules under the organization name, contents title or headings, lines between contents entries and lines above footers.
4. Never alternate table row shading in Word or CSS (`tbody tr:nth-child(even) td { background: ... }`). Only the header row is dark. Use pure white (`#FFFFFF`) for every data cell. The sole exception is the cover's document control table, with `#F4F4F5` labels on the left and `#FFFFFF` values on the right.
5. Restrict bold text (`<strong>` or `run.bold`).
   - In table bodies, allow bold only in the first column (`idx == 0`). Keep all other columns regular, including RACI matrix `A` entries and statuses.
   - Outside tables, allow bold only for headings, the cover title, level 1 contents entries, coded rule or clause titles (e.g. `REG-ORG-01 - ...`) and paragraph or list lead-ins immediately followed by a colon (e.g. `Explicit assumption: ...`).
   - Strip Markdown bold elsewhere, including mid-sentence emphasis and list items without a colon.
6. Leave the top margin empty on every page. Omit running headers.
7. Prevent rivers of white space in justified HTML/PDF text. Insert `<wbr>` after slashes between alphanumeric characters (`([A-Za-zÀ-ÿ0-9])/([A-Za-zÀ-ÿ0-9])` becomes `\1/<wbr>\2`).
8. Keep raw Markdown out of visible HTML, PDF and DOCX text. Remove stray `**`, isolated `*` and backticks.

## 3. Visual style, typography and reference CSS

### Default palette (Option B - Carbon and Anthracite)

Use neutral grays without a blue tint.

| Color | Use |
| --- | --- |
| `#18181B` | Organization, cover title, H1, level 1 contents, rule titles and document control labels |
| `#27272A` | Body and table text, table header background with white text |
| `#3F3F46` | Cover subtitle, level 2 contents, notes and signature block |
| `#52525B` | H2, kicker, cover classification and italic standards references |
| `#71717A` | Running and cover footers |
| `#D4D4D8` | Table borders (`0.6pt`) and document control borders (`0.75pt`) |
| `#F4F4F5` | Document control label column only |
| `#FFFFFF` | Page and table data cells |

For Dark Steel, substitute `#24303C`, `#4A5D70`, `#CBD2D9` and `#F3F5F7`. Keep the remaining rules unchanged.

### Typography and page layout

- Use `IBM Plex Sans` (400, 500, 600, 700 and italic 400/600). Fall back to `Calibri, "Segoe UI", Arial, sans-serif`.
- Use the requested report language or infer it from the source. Adapt generated labels, quotation marks, punctuation spacing and number formatting to the language of each passage. Preserve values, units, identifiers, URLs and literal code.
- In French prose, use guillemets (`« ... »`) instead of straight quotes. Insert a nonbreaking space (`&nbsp;` in HTML or `\u00A0` in DOCX) before `:`, `;`, `?`, `!`, `%` and `»`, and after `«`.

### PDF page settings

- Portrait pages use `size: A4 portrait; margin: 17mm 16mm 18mm 16mm;` or margins of `18mm 16mm 19mm 16mm`.
- For `@page :first`, use `margin: 18mm 17mm 16mm 17mm; @bottom-left { content: none; } @bottom-right { content: none; }`.
- For full-page diagrams, use `@page landscape_page` with `size: A4 landscape; margin: 11mm 13mm 14mm 13mm;`.
- Use `font-size: 7.8pt; color: #71717A; padding-top: 3.5mm;` for the running footer without a top rule. Set `@bottom-left` to `"<ORGANIZATION> - <REF> v<X.Y> - <Classification>"` and `@bottom-right` to `"Page " counter(page) " / " counter(pages)`.
- Page 1 uses `min-height: 256mm; display: flex; flex-direction: column; justify-content: space-between; page-break-after: always;`. Include the organization and classification, a bold `23pt` title, a `10.5pt` subtitle with `max-width: 92%`, the two-column document control table and a cover footer note.
- Page 2 starts with the contents title (`Sommaire` in French). Group level 1 and 2 entries by section using spacing alone (`padding: 6px 0 7px 0`). End with `page-break-after: always;`.

### Type scale

- Body paragraphs use `9.5pt` to `9.7pt`, line height `1.46` to `1.48` and `text-align: justify; orphans: 3; widows: 3; margin-bottom: 9px;`.
- Keep the paragraph immediately before a table with the table using `keep-with-next` (`break-after: avoid;` in CSS or `keep_with_next = True` in Word).
- Set `break-after: avoid` on all three heading levels. Use no borders.
  - H1 uses bold `13.2pt`, `#18181B`, `margin: 24px 0 11px 0`.
  - H2 uses bold `10.8pt`, `#52525B`, `margin: 16px 0 7px 0`.
  - H3 uses semibold `9.8pt`, `#27272A`, `margin: 12px 0 5px 0`.
- Notes and blockquotes use `9.1pt`, `#3F3F46`, `padding-left: 10px` without borders or backgrounds.
- Keep coded clauses (`REG-*`) together with `break-inside: avoid`. Use bold `#18181B` titles and italic `8.9pt` standards references in `#52525B`.

### Multipage tables

```css
thead { display: table-header-group; }
tr { break-inside: avoid; page-break-inside: avoid; }
th { background: #27272A; color: #FFFFFF; font-weight: 600; padding: 5.5px 6.5px; border: 0.75pt solid #27272A; vertical-align: bottom; }
td { background: #FFFFFF; color: #27272A; padding: 5px 6.5px; border: 0.6pt solid #D4D4D8; vertical-align: top; overflow-wrap: break-word; }
```

Repeat headers and keep rows intact. Use `8.3pt` for up to four columns, `8.1pt` for five, `7.9pt` for six and `7.7pt` with `4px 5px` padding for seven or more.

### SVG appendices

Use a white background, IBM Plex Sans and the Carbon and Anthracite palette. Reserve subtle pastel accents for distinguishing critical areas. Remove colored strips across cards, decorative borders and redundant subtitles.

- For PDF, remove any internal Google Fonts `@import url(...)` before inlining the SVG. The host HTML already loads IBM Plex Sans. Fit the diagram to an A4 landscape container with `page: landscape_page;`.
- For Word compatibility, convert each SVG to a 300 DPI PNG before inserting it in a landscape A4 section.

## 4. Workflow

### Step 1 - Prepare the Markdown

Before transforming the sources, inventory the expected sections, tables and rows, numeric values with units, and appendices for each deliverable. Track approved edits and redactions separately.

1. Check heading levels (`#`, `##`, `###`). When combining files, prefix subheadings with the parent chapter number to maintain continuous numbering. For example, in chapter 2, `1.` becomes `2.1.` and `1.1.` becomes `2.1.1.`.
2. Replace em and en dashes with ASCII hyphens, convert straight quotes to guillemets in French prose and remove emoji and unnecessary `---` separators.
3. For anonymous reports, remove all forbidden references, including school, cohort, candidate, instructor and exam names.

### Step 2A - Generate PDF via HTML and headless Chromium

Write a dedicated Python script such as `build_pdfs.py` in a working directory.

1. Parse Markdown using the bold rules (`render_leadin_item` outside tables and `idx == 0` in data rows). Render inline code as plain text, apply section 3 typography (`french_nbsp` only for French prose), add `<wbr>` after eligible slashes and use `keep-with-next` before tables. Generate the contents from level 1 and 2 headings.
2. Assemble the cover, contents, body and optional landscape SVG appendices using the CSS in section 3.
3. Print to PDF using a headless browser.

```powershell
& "C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe" `
  --headless=new --disable-gpu --no-pdf-header-footer `
  --virtual-time-budget=6000 `
  --print-to-pdf="<output.pdf>" "<source.html>"
```

Adjust the executable path for Chrome or Edge on Windows or the installed Chrome or Chromium browser on Linux or macOS.

### Step 2B - Generate editable native DOCX when requested

Build the document directly with `python-docx` using the same visual style. Never convert HTML or PDF into Word.

1. **Check for IBM Plex Sans locally.** Look for `IBMPlexSans*.ttf` or `.otf` files in `C:\Windows\Fonts` and `%LOCALAPPDATA%\Microsoft\Windows\Fonts` on Windows, or `/Library/Fonts` and `~/Library/Fonts` on macOS. On Linux, run `fc-list | grep -i "IBM Plex Sans"`.
   - If missing, continue and still specify IBM Plex Sans in the Word styles. Tell the user at handoff that the host lacks the font and that installing it from Google Fonts lets Word display the intended typeface instead of a fallback such as Calibri.
2. **Configure native Word styles.**
   - Set `Normal` to IBM Plex Sans, `9.5pt`, `#27272A`, justified, with `1.15` to `1.2` line spacing and `6pt` after paragraphs.
   - Use bold and `keep_with_next = True` for all three heading styles. Set `Heading 1` to `13pt` in `#18181B` without borders, `Heading 2` to `10.8pt` in `#52525B` and `Heading 3` to `9.8pt` in `#27272A`.
   - Apply the bold rules from section 2 and the typography from section 3 in Word runs. Use French nonbreaking spaces (`\u00A0`) only in French prose.
3. **Create a native cover, contents and footer.**
   - Set `section.different_first_page_header_footer = True` and leave all page headers empty.
   - On page 1, add the title, subtitle and a native two-column document control table. Use `#F4F4F5` on the left, `#FFFFFF` on the right and `0.5pt` borders in `#D4D4D8`. Insert a page break.
   - On page 2, add the contents title (`Sommaire` in French) and a native `TOC \o "1-2" \h \z \u` field. Add `<w:updateFields w:val="true"/>` to `settings.xml` to request a field refresh when Word opens the document. Insert a page break.
   - From page 2 onward, use a footer without a top rule. Place `<ORGANIZATION> - <REF> v<X.Y> - <Classification>` on the left and native `PAGE` and `NUMPAGES` fields at a right tab stop. Use `7.8pt` in `#71717A`.
4. **Build editable Word tables.**
   - Use `doc.add_table(...)`, `autofit = False` and explicit column widths.
   - Use `#27272A` headers with bold white text and `<w:tblHeader/>` to repeat them on subsequent pages.
   - Use uniform `#FFFFFF` data cells with `0.5pt` borders in `#D4D4D8`. Add `<w:cantSplit/>` to each row to prevent splitting across pages. Set `keep_with_next = True` on the preceding paragraph.
5. **Add landscape diagram appendices.** Start a new section (`WD_SECTION.NEW_PAGE`), set `WD_ORIENT.LANDSCAPE`, swap `page_width` and `page_height` and use `12mm` margins. Fit each 300 DPI PNG to the available width.

### Step 3 - Run seven automated checks

Run these checks by script for each deliverable before visual review.

1. **Dashes.** Require zero occurrences of `\u2014` and `\u2013` in visible HTML, PDF and DOCX text.
2. **Markdown.** Require zero leaked `**` markers or backticks in visible HTML and DOCX text.
3. **Formatting.** Check generated HTML for alternating row shading, `border-left` and `<hr>`. Verify uniform `#FFFFFF` data cell backgrounds in DOCX.
4. **Fonts.** Inspect the fonts used by PDF text on each page and their embedding status with `pdffonts` or a PDF library. Allow subset prefixes. Verify that IBM Plex Sans is used and embedded for the intended text. Investigate substitutions and missing glyphs. A font name in the file alone proves neither use nor embedding. For DOCX, check local installation and explicitly report a missing font as described in step 2B.
5. **Pagination and structure.** Count PDF pages exactly, also excluding appendices where applicable, and compare with the target. For DOCX, verify `tblHeader`, `cantSplit` and the `PAGE` and `NUMPAGES` fields.
6. **Anonymity when required.** Remove identifying information from the output, including author and last editor names, PDF document information and XMP, annotations, DOCX core and custom properties, comments and revision history. Check these fields and extracted text, including headers and footers, case-insensitively for forbidden terms. Require zero matches. Inspect diagrams and images for visible identifiers. If any area remains unverified, disclose it and do not claim full anonymity.
7. **Content integrity.** Compare extracted text and table data from each final file against the source inventory. Account for line wrapping, repeated headers, localized formatting and approved changes. Reconcile missing or duplicated sections, rows, values, units and appendices with the source. Resolve unexplained differences before delivery.

### Step 4 - Review rendered pages

Review every page of each requested PDF. For DOCX, export a temporary PDF from the actual Word file in a separate directory, even when a separately generated PDF exists. Stop at the first successful export. Allow one attempt per renderer per revision with a finite timeout. If Word hangs or fails, move on to LibreOffice if available. Clean up only the preview files and processes created for this task.

If no DOCX preview can be inspected, complete the structural and content checks, disclose the limitation once at handoff and deliver the DOCX. Do not claim verified pagination or visual quality for that file. This exception never waives review of a requested PDF.

1. Render each PDF page to PNG at 150 DPI using `pdftoppm -png -r 150`, `pypdfium2` or `fitz`.
2. Inspect every page of the final deliverable. Pay particular attention to the cover, contents, dense tables, chapter breaks, last page and diagram appendices. Check for the following issues.
   - Nearly empty or orphaned trailing pages.
   - Split table rows or headings stranded at the bottom of a page.
   - Rivers of white space in justified paragraphs.
   - Horizontal overflow or overlapping elements in tables and SVG diagrams.
3. Fix defects in the source, CSS or Word layout. Regenerate affected files, repeat the checks and review the updated pages.

### When to consult the user

Pause for a brief decision only in these cases.

- A strict page limit requires condensing substantive content or splitting the report into multiple documents.
- A complex SVG requires a decision about content or simplification before finalization.
- Required cover details such as author, classification or anonymity are missing or contradictory.

## 5. Completion and handoff

The report is complete when all requested PDF and DOCX files exist at the expected paths, all applicable checks pass and every requested PDF and available DOCX preview passes visual review. Follow the fallback in step 4 for unavailable DOCX previews.

Keep the handoff concise.

1. Link to each generated file and give the exact page count for each PDF.
2. Report all seven results, including PDF font embedding and local IBM Plex Sans availability for DOCX. Mark inapplicable checks explicitly.
3. For DOCX, name the renderer or state that visual review was unavailable. Summarize the pages reviewed, adjustments and remaining placeholders such as `[First name LAST NAME]`.
4. When delivering both formats, flag any missing local IBM Plex Sans installation. Remind the user to export the PDF again from Word after manual DOCX edits to keep pagination aligned.
