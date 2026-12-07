# LibreOffice (soffice, headless)

**Use for:** Rendering generated .docx files to PDF and page images to check layout before a person opens them in Word.
**Status:** Active

**TL;DR:** Trust it for layout (page count, margins, spacing, tables, tracked-change colors). Do not trust it for Hebrew (RTL) punctuation, some digit runs or comments shown in the margin: check those in Word.

## Setup & access

- Installed with Homebrew (`/opt/homebrew/bin/soffice`). Run `soffice --headless --convert-to pdf <file>`; then `pdftoppm -jpeg` (Poppler, see `Infra/poppler.md`) turns the pages into images to look at.
- Fonts come from the Mac. David (the usual Hebrew legal font) sits in `~/Library/Fonts` and in Word's own font folder, so LibreOffice renders it.

## Scars & gotchas

- **Hebrew RTL preview shows parentheses unmirrored** - In a right-to-left paragraph `(טקסט)` comes out as `)טקסט(`, even in a test paragraph that is one plain run with `w:rtl`, with either David or Arial as the complex-script font. Word shows the same file correctly. Never rewrite RTL punctuation because of a LibreOffice render.

- **Some David digit runs render spaced in groups of three** - `123 456 789` on a signature line while Word shows `123456789`. Same rule: verify numbers in Word.

- **The PDF export with comments in the margin is no way to read the comments** - `soffice --headless --convert-to 'pdf:writer_pdf_Export:{"ExportNotesInMargin":{"type":"boolean","value":"true"}}' file.docx` puts each comment in a box in the margin. A long comment is cut off mid-sentence under the comment icon, and a Hebrew comment is laid out left to right (first word and list numbers on the left), even when its paragraphs carry `w:bidi` and its runs `w:rtl`. The RTL body text on the same page comes out right. Use it to see where comments are anchored; read their text in Word or in `word/comments.xml`.

## Conclusions / best practices

- Use the LibreOffice render to check layout. Before calling a Hebrew document done, open it in Word and check the RTL glyph order there.
- A Hebrew PDF someone will sign comes from Word, never from LibreOffice (AppleScript export: `Infra/macos.md`, the Word save-as-PDF scar).
