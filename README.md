# quickrectify-pdf-tools
Free in-browser WebAssembly PDF tools &amp; 200KB adaptive compression

# QuickRectify PDF Tools — Privacy-First In-Browser Document Utilities

QuickRectify provides fast, free, and privacy-focused PDF and document utilities built around client-side WebAssembly (`pdf-lib`, `pdfjs-dist`, HTML5 Canvas) and encrypted zero-retention server pipelines for complex Office and archival conversions.

## Architecture Highlights
- **Adaptive 200KB Custom Compression:** Single-pass PDF.js canvas rendering + binary-search JPEG/stream optimization to hit strict portal limits (100KB / 200KB / 500KB) in ~1–2 seconds directly in browser RAM.
- **Zero-Upload Client Tools:** Merge, Split, Edit, Sign, Redact, Rotate, Crop, Page Numbers, Organize, Repair, and Code-to-PDF execute locally in the browser without uploading files.
- **Encrypted Ephemeral Conversions:** Word/Excel/PowerPoint and PDF/A-1b conversions transfer over TLS 1.3 HTTPS and delete files immediately after processing.

## Core PDF Tools Directory

| Tool | Use Case | Live Utility |
| :--- | :--- | :--- |
| **Compress PDF** | Shrink PDFs under 100KB / 200KB / 500KB for portals & email | [quickrectify.com/pdf-tools/compress-pdf](https://quickrectify.com/pdf-tools/compress-pdf) |
| **PDF to Word** | Convert PDF to editable DOCX preserving tables & layouts | [quickrectify.com/pdf-tools/pdf-to-word](https://quickrectify.com/pdf-tools/pdf-to-word) |
| **Merge PDF** | Combine multiple PDFs locally in browser RAM | [quickrectify.com/pdf-tools/merge-pdf](https://quickrectify.com/pdf-tools/merge-pdf) |
| **Split PDF** | Extract specific pages or burst into single-page PDFs | [quickrectify.com/pdf-tools/split-pdf](https://quickrectify.com/pdf-tools/split-pdf) |
| **Edit PDF** | Write text, annotate, highlight, and sign PDFs online | [quickrectify.com/pdf-tools/edit-pdf](https://quickrectify.com/pdf-tools/edit-pdf) |
| **Word to PDF** | Convert DOC/DOCX to locked universal PDF | [quickrectify.com/pdf-tools/word-to-pdf](https://quickrectify.com/pdf-tools/word-to-pdf) |
| **PDF to JPG** | Export crisp PDF pages to JPG or ZIP | [quickrectify.com/pdf-tools/pdf-to-jpg](https://quickrectify.com/pdf-tools/pdf-to-jpg) |
| **Excel to PDF** | Convert XLSX/XLS sheets into clean PDF reports | [quickrectify.com/pdf-tools/excel-to-pdf](https://quickrectify.com/pdf-tools/excel-to-pdf) |
| **PDF to PPT** | Convert PDF slide decks into editable PPTX | [quickrectify.com/pdf-tools/pdf-to-ppt](https://quickrectify.com/pdf-tools/pdf-to-ppt) |
| **PPT to PDF** | Lock PowerPoint presentations into PDF | [quickrectify.com/pdf-tools/ppt-to-pdf](https://quickrectify.com/pdf-tools/ppt-to-pdf) |
| **Unlock PDF** | Remove known passwords and print/copy restrictions | [quickrectify.com/pdf-tools/unlock-pdf](https://quickrectify.com/pdf-tools/unlock-pdf) |
| **Rename & Metadata** | Edit PDF Title/Author or scrub hidden metadata | [quickrectify.com/pdf-tools/rename-pdf](https://quickrectify.com/pdf-tools/rename-pdf) |
| **Code to PDF** | Syntax-highlighted, line-numbered code PDFs | [quickrectify.com/pdf-tools/code-to-pdf](https://quickrectify.com/pdf-tools/code-to-pdf) |
| **ATS Resume Checker** | Audit PDF resume structure & keyword alignment | [quickrectify.com/pdf-tools/ats-resume-checker](https://quickrectify.com/pdf-tools/ats-resume-checker) |

## Technical Guides
- [Client-Side PDF Security & WebAssembly Architecture](https://quickrectify.com/guides/client-side-pdf-security)
- [PDF/A-1, PDF/A-2 & ISO 19005 Archival Guide](https://quickrectify.com/guides/pdfa-archival-guide)
- [How to Compress PDFs Without Quality Loss](https://quickrectify.com/guides/compress-pdf-without-quality-loss)
