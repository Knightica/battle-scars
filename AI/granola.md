# Granola (notes.granola.ai)

**Use for:** Reading meeting notes that someone shares from Granola (AI meeting notes) as a public link.
**Status:** Active (read-only, via share links)

## Setup & access

- No API or MCP in use. The notes arrive as a public share link: `https://notes.granola.ai/t/<id>`.

## Scars & gotchas

- **Share links return 403 to WebFetch** - `curl -sL` with a desktop browser User-Agent returns 200. The page HTML has almost no visible text: the notes sit in the Next.js `self.__next_f.push([1,"..."])` chunks. Join the chunks, unescape (`unicode_escape`), and pull the `"text":"..."` values to get the notes in order. Each note links to a second share URL for chatting with the transcript.

- **The "chat with transcript" link does not expose the transcript** - It serves the same notes payload as the main share page; the transcript itself is not public, so record the meeting yourself if you need verbatim text. The notes text also appears twice in the RSC payload (two renders of the same block): dedupe before saving.

- **WebFetch no longer returns 403, but it gets only the page title** - It fetched a share link and saw just the note title, no notes. The curl recipe above still works: joining the `__next_f` chunks and decoding them with `json.loads('"' + raw + '"')` gave clean Hebrew and punctuation. The payload also carries `"title"` and `"created_at"` (UTC) for the meeting header.

## Conclusions / best practices

- Fetch share links with `curl` and a desktop User-Agent, then decode the `__next_f` chunks; do not rely on WebFetch.
- The notes are a summary, not a transcript: record the meeting yourself when you need verbatim text.
