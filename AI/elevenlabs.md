# ElevenLabs (Speech to Text, Scribe v2; Text to Speech)

**Use for:** Transcription of Hebrew and English audio with word timestamps and speakers, and text to speech.
**Status:** Active

## Setup & access

- At signup pick ElevenCreative (it holds Speech to Text; ElevenAgents is for voice agents). Open the account under whoever owns the data: the account history holds every transcription.
- Developers > API Keys. Restrict the key: Speech to Text = Access, everything else (History included) = No access. Header `xi-api-key`.
- `POST https://api.elevenlabs.io/v1/speech-to-text`, multipart: `model_id=scribe_v2`, `file` (or `source_url`), `diarize=true`, `timestamps_granularity=word`, repeated `keyterms` (up to 1000, each under 50 characters and 5 words).
- Creator plan list price (late 2026): $22/month (first month $11) with about 100 h of transcription; keyterms add $0.05/h. Yearly saves two months.

## Scars & gotchas

- **API keys can carry their own credit cap, separate from the account balance** - TTS then fails with 401 `quota_exceeded`: "exceeds your API key (<key-name>) quota of <cap>. You have <n> credits remaining". Raise the key's limit under Developers > API Keys; the account itself may still have credits.

- **The dashboard pushes an `npx @elevenlabs/cli onboard` prompt for coding agents** - Not needed for a direct API call, and it writes keys into `.env` files. Skip it.

- **curl `-F file=@<path>` breaks on `;` or `,` in the path** - curl reads them as field options and file lists; a title in the folder name was enough. Upload through a plain-named symlink.

- **Synchronous calls on long audio take minutes** - About 40 s for 3 min, about 2 min for 10 min. Node's fetch gives up on headers after 300 s; we call curl with `-m 3600`.

- **`words[]` includes `spacing` entries with their own times** - Only `word` entries should move turn boundaries when you build speaker turns.

## Conclusions / best practices

- One restricted key per job. Keep the raw response as the archive and rebuild views from it.
