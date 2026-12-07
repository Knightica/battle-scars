# Microsoft Word (.docx comments)

**Use for:** Rewriting, merging and adding comments in a .docx by editing its XML (unpack, edit, zip, validate), for a document someone will open in Word.
**Status:** Active

**TL;DR:** One comment lives in up to four XML parts plus three anchors in `document.xml`, tied together by ids. Rewrite comments in place, keep each one's last-paragraph `w14:paraId`, and remove a comment from every part at once.

## Setup & access

- Unpack with Python's `zipfile` (not `unzip`), merge adjacent runs that carry identical formatting so text is not split across several `w:r` elements, edit, zip back, then validate the result against the original. Schema validation needs `lxml` and `defusedxml` (pip, in a scratch venv).

## Scars & gotchas

- **A comment is spread over up to four parts, plus three anchors in the body** - Removing one means removing it from every part and dropping its anchors.
  - `word/comments.xml`: the `w:comment` (id, author, date, initials) and its paragraphs.
  - `commentsExtended.xml`: one `w15:commentEx` per comment, keyed by `w15:paraId`, the `w14:paraId` of the comment's **last** paragraph. `w15:paraIdParent` marks a reply, `w15:done` the resolved state.
  - `commentsIds.xml`: `w16cid:commentId`, that paraId to a `w16cid:durableId`.
  - `commentsExtensible.xml`: `w16cex:commentExtensible`, the durableId to `w16cex:dateUtc`.
  - `document.xml`: `w:commentRangeStart`, `w:commentRangeEnd` and a run with `w:commentReference`, all carrying the comment's `w:id`.
  - Not every Word writes all four. A draft from one author had only `comments.xml` and `commentsExtended.xml`; the same file after a second person commented in it had all four.

- **Keep the last paragraph's `w14:paraId` when you rewrite a comment** - `commentsExtended.xml` and `commentsIds.xml` find the comment through it, so a new id cuts the comment off from its thread, its resolved state and its durable id. New paragraphs go before the last one, or the last one keeps the old id.

- **A reply is a separate `w:comment`** - Only `w15:paraIdParent` (the parent's last-paragraph paraId) links it to its parent, and it has its own anchors around the parent's range. To fold a reply into its parent, add its text to the parent, then remove the reply from every part and drop its anchors.

- **Hebrew comment paragraphs need `w:bidi`, not only `w:rtl` runs** - Word saved `w:bidi` on every Hebrew comment paragraph and `w:rtl` on its runs, with the one Latin word in its own run without `w:rtl`. Comments from another source had `w:rtl` runs but no `w:bidi`, so their paragraph direction is left to right. Build new Hebrew comments in the shape Word writes.

## Conclusions / best practices

- Rewrite comments in place instead of deleting and re-adding them: authors, dates and threads survive.
- Read comments in Word. LibreOffice's PDF with margin comments cuts them off and lays Hebrew out left to right (`Infra/libreoffice.md`).
- Word's own PDF export through AppleScript: `Infra/macos.md`.
