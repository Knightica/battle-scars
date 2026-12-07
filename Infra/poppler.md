# Poppler (pdftotext, pdftoppm, pdfinfo, pdfimages)

**Use for:** Reading PDFs from the command line: the text of a received document (`pdftotext`), page images to look at (`pdftoppm`), metadata (`pdfinfo`), embedded images such as stamps (`pdfimages`).
**Status:** Active

**TL;DR:** Fine for English. On Hebrew (RTL) PDFs the text comes out in visual order, full of bidi control marks: strip the marks in Python, and check numbers, punctuation and who wrote what on a page image before quoting.

## Setup & access

- Installed with Homebrew (`pdftotext`, `pdftoppm`, `pdfinfo` in `/opt/homebrew/bin`).
- `pdftotext -layout <file> out.txt` keeps the columns. `pdftoppm -jpeg -r 90 <file> pg` writes `pg-1.jpg`, `pg-2.jpg` and so on, to look at.
- `pdfinfo` shows the author, the app that made the file and the dates (printed in the Mac's own time zone).

## Scars & gotchas

- **Hebrew text comes out full of bidi control marks** - U+200E, U+200F and U+202A to U+202E. macOS (BSD) `sed` refuses them as a range (`RE error: invalid character range`). Strip them in Python: `re.sub('[\u200e\u200f\u202a-\u202e]', '', text)`.

- **Punctuation in RTL lines lands on the wrong side** - Parentheses, colons, periods and the ₪ sign move to the other side of the words or numbers next to them, and with `-layout` the margin comments interleave with the body lines. Quote clause numbers, amounts and dates from the page image, not from the text.

- **Word comments in a PDF from Hebrew Word print as "[1] עם הערות:"** - Hebrew Word's "Commented [initials+n]:". Empty brackets mean the comment author had no initials set: the PDF does not say who wrote the comments, and the `Author` field is the original document's creator, not the editor.

- **Checking a signed copy that came back against the one you sent** - `pdfinfo` both: the same CreationDate with a later ModDate means they signed on top of your file. `pdftotext` both, strip the bidi marks, diff the lines (`difflib`): only the fields they filled in (a date, the signer's name) should differ. `pdftoppm -png` both at the same `-r` and `cmp` the page files: an untouched page comes out byte-identical. A stamp or signature they added is an embedded image: `pdfimages -list` finds it, `pdfimages -png -f <page> -l <page>` saves it at its own resolution, sharper than any page render (read numbers on a stamp from that image).

- **`pdftoppm -x -y -W -H` crop in pixels at the `-r` you pass, not in points** - A crop measured on a 110 dpi preview and rendered at 400 dpi came out blank white. Scale the coordinates by the ratio of the two resolutions, or pull an embedded image with `pdfimages` instead.

## Conclusions / best practices

- The text is for searching and quoting words. Numbers, layout and who wrote what come from the page image.
