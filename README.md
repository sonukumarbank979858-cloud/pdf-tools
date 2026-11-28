# PDF Tools

Every tool you need to work with PDFs in one place. 100% free, and everything runs in your browser — your files are never uploaded.

Live site: https://sonukumarbank979858-cloud.github.io/pdf-tools/

## Tools (34)

**Organize PDF**
- Merge PDF
- Split PDF
- Remove Pages
- Extract Pages
- Organize PDF
- Scan to PDF (phone camera, black & white enhance)

**Optimize PDF**
- Compress PDF
- Repair PDF
- OCR PDF (English + Hindi, searchable PDF and .txt) — beta
- Resize Image (presets for government-form photo and signature sizes)

**Convert to PDF**
- JPG to PDF
- Word to PDF (.docx)
- PowerPoint to PDF (.pptx, basic) — beta
- Excel to PDF (.xlsx, .xls, .ods, .csv)
- HTML to PDF (paste HTML or pick a file)

**Convert from PDF**
- PDF to JPG
- PDF to Word (.docx, text, headings and lists)
- PDF to PowerPoint (.pptx, one slide per page)
- PDF to Excel (.xlsx, tables by position)
- PDF to PDF/A (basic, adds PDF/A-2b metadata, not validated) — beta

**Edit PDF**
- Rotate PDF
- Add Page Numbers
- Add Watermark
- Crop PDF
- Edit PDF (text, images, rectangles, freehand)
- PDF Forms (fill and optionally flatten)

**PDF Security**
- Sign PDF (draw or type)
- Unlock PDF
- Protect PDF (password)
- Redact PDF
- Compare PDF

**PDF Intelligence**
- AI Summarizer (offline extractive summary) — beta
- Translate PDF (extracts text, opens Google Translate on request) — beta
- PDF to Markdown

## How it works
A single self-contained `index.html` (all CSS and app code inline). Libraries load from pinned CDN URLs:
pdf-lib, pdf.js 3.11.174 and JSZip on page load; tesseract.js, mammoth, SheetJS, docx, PptxGenJS, jsPDF (+ autotable), html2canvas and diff-match-patch only when the tool that needs them is opened.

Some tools rebuild pages as images to work in the browser (Compress, Unlock, Protect, Redact, Repair fallback, Word/HTML/PowerPoint to PDF); their result screens say so.

## Use
Open `index.html` in any modern browser (internet needed to load the libraries).

To host it free, enable GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
