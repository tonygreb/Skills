---
name: kdp-print-publishing
description: >-
  Create and publish an original print-on-demand book on Amazon KDP. Validate
  demand from high-review listings, design interiors and covers that are not
  look-alikes, and meet trim, bleed, margin, and 300 DPI PDF specs. Use when
  planning, producing, or uploading a paperback or hardcover.
metadata:
  author: Tony Grebmeier
  version: "1.0"
---

# KDP print publishing

Publish an original book through [kdp.amazon.com](https://kdp.amazon.com). Demand is borrowed from the market. The cover, the interior, the title, and the subtitle are not.

Re-read Amazon's current pages before you upload. The numbers below are the working defaults from KDP's paperback manuscript help ([trim, bleed, and margins](https://kdp.amazon.com/en_US/help/topic/GVBQ3CMEQW3W2VL6), [submission guidelines](https://kdp.amazon.com/en_US/help/topic/G201857950)). If the help page disagrees with this skill, the help page wins.

## 1. Validate demand

Search Amazon for the reader's job ("daily gratitude journal", "meal planner for shift workers"), not for a scheme ("KDP niches that print money").

A niche is worth a draft when you can show all of these:

- Several books in the niche have a large review count (use the user's bar; default is multiple listings past 500 reviews, or the category's obvious leaders if you record their actual counts).
- Those listings are real products a shopper can understand from the title and cover.
- You can name a reader they serve poorly, in one sentence, without copying their subtitle.

Record a demand note with six listings: title, ASIN, review count, price, trim if you can see it, and the gap you will serve. Screenshots stay in the working folder. They are reference for the gap, not art to trace.

Walk away when the niche only exists as a trademark, a living person's name, a TV or film title, or a single dominant book whose trade dress is the entire niche. "The same book with a different color" is not a gap.

## 2. Design original work

Write a one-page brief before you open a design tool:

- Reader and the job the book does on a Tuesday
- Interior system (what repeats on each page: prompt, table, tracker, chapter)
- What is deliberately unlike the top three covers (layout, metaphor, type mood)
- Title and subtitle in your own words
- Trim size and ink (black on white, black on cream, or color)

Original means:

- Interiors are written or drawn for this book. A public-domain text, if you use one, is allowed only with a substantial original introduction or apparatus, and only if current KDP content rules still allow that edition.
- Covers do not trace another book's layout, character, or distinctive illustration.
- No brand names, team names, character names, or logos in the title, subtitle, or cover unless you hold the rights.
- No "official," "unauthorized biography of a private person," or implied endorsement.
- Metadata describes this book. Keyword lists are not a dump of competitor titles.

If a mock looks like a specific listing at a glance, it fails. Change the structure, not just the hue.

## 3. Choose the trim

Pick the trim the book needs, then confirm page-count caps for that trim and ink on the KDP table before you lock it.

| Job | Usual trim |
| --- | --- |
| Standard nonfiction | 6" × 9" |
| Writing-heavy workbook | 8.5" × 11" |
| Compact journal | 5.5" × 8.5" |

Books wider than 6.12" or taller than 9" are large trim and price differently. Minimum page count is 24 for most black-ink paperbacks. Standard color often starts higher (commonly 72). Look up the cell for your exact trim. Do not assume color is available for every size (A4 / 8.27" × 11.69" standard color is a known gap).

Page count in the print file must be even. KDP rounds up when it is not.

## 4. Interior file

Single pages, in order, one PDF. Not spreads. Not a 2-up imposition.

**No bleed.** Page size equals the trim size. You may upload PDF, DOC, DOCX, RTF, HTML, or TXT. Prefer a print-ready PDF you have already checked.

**With bleed.** Any page that runs art to the edge means the whole file is a bleed PDF.

- Extend art 0.125" (3.2 mm) past trim on the top, bottom, and outside edges.
- Page width = trim width + 0.125".
- Page height = trim height + 0.25".
- Example: a 6" × 9" bleed interior is 6.125" × 9.25".

There is no bleed on the gutter. Keep type and critical lines inside the margins. Art may sit in the bleed; words may not.

### Margins

Outside margins are measured from the trim edge. With bleed, the PDF's extra 0.125" is outside the trim, so content insets are larger on the PDF than the "from trim" number.

| Page count | Inside (gutter) | Outside, no bleed | Outside, with bleed |
| --- | --- | --- | --- |
| 24–150 | 0.375" (9.6 mm) | ≥ 0.25" (6.4 mm) | ≥ 0.375" (9.6 mm) |
| 151–300 | 0.5" (12.7 mm) | ≥ 0.25" | ≥ 0.375" |
| 301–500 | 0.625" (15.9 mm) | ≥ 0.25" | ≥ 0.375" |
| 501–700 | 0.75" (19.1 mm) | ≥ 0.25" | ≥ 0.375" |
| 701–828 | 0.875" (22.3 mm) | ≥ 0.25" | ≥ 0.375" |

Set the gutter from the page count you will actually upload. A 160-page book on 0.375" gutters fails.

- Body text at least 7 pt. Practical body text is 11 pt or larger for journals and 10 pt or larger for prose.
- Embed every font.
- Images at least 300 DPI, and keep them at or under 600 DPI so the file stays manageable. KDP asks for files under 650 MB.
- Flatten transparency. No crop marks, no template guides, no printer slugs in the uploaded PDF.
- Color interiors: follow the current KDP color guidance. Do not invent a CMYK profile if their uploader expects the PDF their template produces. Download their Word or cover template when you are unsure.

## 5. Cover file

All covers use bleed. Download the official template for this trim, page count, and paper, and check it against the formulas below. The template wins if a calculator build and the help page ever differ.

Full-wrap size, from KDP's paperback submission guidelines:

- Spine, black ink on white paper: page count × 0.002252"
- Spine, cream paper: page count × 0.0025"
- Spine, groundwood: page count × 0.00235"
- Spine, color paper: page count × 0.002347"
- Cover width = 0.125" + back trim width + spine + front trim width + 0.125"
- Cover height = 0.125" + trim height + 0.125"
- Bleed is 0.125" (3.2 mm) on every outer edge, and bottom bleed must not be more than 0.125".
- Type and anything that must not be trimmed stays at least 0.25" (6.4 mm) inside the cover's outer edge.

Other cover rules from the same page:

- One continuous image, centered across the spine. 300 DPI. Fonts embedded or outlined. PDF. Flattened. No crop marks.
- Spine text only when the book is more than 79 pages. Keep at least 0.0625" (1.6 mm) between that text and the spine edge, and allow another 0.0625" of binding variance on either side of the fold.
- You may supply a barcode or leave it to KDP. If you leave it to them, keep the template's barcode zone clear of type and important art. A missing or colliding barcode is a common rejection.
- The title on the cover matches the title in the setup form, character for character.
- File names have no emoji or other characters KDP lists as unsupported.

## 6. Publish

At [kdp.amazon.com](https://kdp.amazon.com):

1. Create a paperback (or hardcover, if that is the product) and fill in the title, subtitle, author, and description from the brief.
2. Choose categories you can defend from the book's contents. Set the language.
3. Check KDP's current weekly cap on new titles and submissions before you upload. The cap is per format and resets Sunday at 00:00 UTC.
4. Upload the interior. Run their previewer. Check the first page, a middle spread's gutter, a bleed page if you have one, and the last page.
5. Upload the cover. Check spine alignment and the barcode zone in the previewer.
6. Set the price only after you have seen printing cost. The royalty has to clear print cost, the sales channel cut, and returns. If the user has no price, show the print-cost line and stop for a number.
7. Proof. Order a printed proof when the book has bleed, a spine title, or color. An on-screen preview is enough only for a simple black-ink book with no bleed, and only if the user accepts that risk in writing in the project notes.
8. Publish when the previewer is clean and the proof, if required, is approved. Save the ASIN, the date, and the files you uploaded.

Descriptions and keywords tell the truth. Review counts, ranks, and "bestseller" claims you have not earned stay out.

## Preflight checklist

- [ ] Demand note has six real listings and a gap that is not "copy the top book."
- [ ] Title, subtitle, and cover contain no trademark, character, or look-alike trade dress.
- [ ] Interior page size matches trim, or trim-plus-bleed if any page bleeds.
- [ ] Gutter matches the uploaded page count.
- [ ] Type sits inside the margins. Bleed art extends the full 0.125".
- [ ] Images are 300 DPI or better. Fonts are embedded. File is single-page PDF under 650 MB.
- [ ] Cover size matches the template for this page count and paper, including the spine multiplier for that paper.
- [ ] Spine text is absent unless the book is over 79 pages, and it clears the spine edge by 0.0625".
- [ ] Barcode zone is empty if KDP is placing the barcode.
- [ ] Previewer checked: start, gutter, bleed, end, spine.
- [ ] Price is above print cost with the royalty the user chose.
- [ ] Proof decision is recorded.

## What you return

The demand note, the one-page brief, the trim and margin math, the file paths, the preflight checklist, and either the KDP draft status or the exact blocker (missing price, failed previewer page, trademark risk). Do not click Publish unless the user asked you to publish.
