# Pocket (heypocketai.com)

**Use for:** Voice capture of in-person meetings, calls and memos, turned into transcript, summary, action items and mind map. Reachable from agents through an MCP server, a public REST API and signed webhooks.
**Status:** Active

## Setup & access

- Device on the back of the phone (MagSafe). Slider up = call mode, down = conversation mode. Side button: press to record, hold 5 s for power.
- Phone app does the sync. The desktop app (macOS/Windows) records Zoom, Teams and Meet locally from mic plus system audio, with no bot in the call. It reads the device only over USB-C, and USB Mode must be enabled in the phone app under Storage Management & Sync > Web Sync.
- API key: phone app Settings > Developer > API Keys, prefix `pk_`. Keep it in a secret store (macOS Keychain) and inject it at MCP launch; never paste it into chat.
- REST base `https://public.heypocketai.com/api/v1`, Bearer auth. MCP at `https://public.heypocketai.com/mcp` (Streamable HTTP).
- Pro plan is required for the MCP tools `get_pocket_conversation` (full transcript, summary, signed audio URL) and `query_pocket_meetings` (natural-language question over all meetings), and for custom summary templates.

## Scars & gotchas

- **Public API `GET /public/recordings` is not strictly newest first** - A "first id not seen before" watcher returned a recording from two days earlier. Filter by `recording_date` after the call started instead. Transcript can lag minutes after the audio is available; the signed audio URL works earlier, so local Whisper (`whisper-cli`, large-v3-turbo, `-l he`) gives a transcript immediately.

- **MCP sessions are not sticky** - With a valid `mcp-session-id`, about half of the requests land on an instance that does not hold the session and answer 404 "session not found". The `notifications/initialized` message is usually the first casualty. mcp-remote (0.14.3) and Claude Code's native `type: http` client both abort the handshake. Fix: a small stdio bridge that serialises requests, retries session misses (8 attempts), re-initialises when they run out, and swallows failed notifications. The plain REST API has no sessions and is unaffected.

- **No background sync** - The device keeps recordings until the phone app is opened. Tested: 8 minutes with the app closed and nothing reached the cloud. After opening, the recording was in the cloud in seconds, the transcript followed in about 1 min, and `summary.completed` fired about 2.5 min after opening. Design automations around the app-open moment, not a timer.

- **Installer DMG steals the volume name** - The desktop installer image mounts as `/Volumes/Pocket`. While it is mounted, the device mounts as `Pocket 1` and the desktop app says "We couldn't find your Pocket". Eject the DMG and remount the device.

- **Raw audio is reachable over USB** - The device is an exFAT drive with plain MP3s at `RECORD/<YYYY-MM-DD>/<YYYYMMDDHHMMSS>.mp3`. That gives a backup or a phone-free import path through `POST /public/recordings/upload-url`.

- **Pocket's action-item extraction misses spoken Hebrew tasks** - A spoken Hebrew request to open a task on a project board came out as "received a task", with zero action items. Downstream automations must read the raw transcript, not only Pocket's action items. The Hebrew transcript itself was word-perfect, detected at 0.999 confidence. Summaries come out in English.

- **Profile and settings endpoints reject personal keys** - `/public/users/{id}/settings` (profile, learned preferences, default template) needs an organization key with `users:read` or `users:write`. A personal key gets 403 "insufficient scope". The app offers no way to create an organization, so it is not self-serve. The auto-generated profile learns from every recording, test memos included, so it drifts.

- **Call mode reads the phone's earpiece through a contact mic** - With AirPods the other side most likely goes unrecorded (inferred, not yet tested). Workarounds: iPhone native call recording (iOS 18.1+, cellular and FaceTime) uploaded through the API, or the desktop app for calls taken on the Mac.

- **Dictionary limits** - Custom words and corrections apply only to future recordings under 1 hour, never retroactively.

- **Webhook header format** - `X-HeyPocket-Timestamp` is Unix milliseconds; `X-HeyPocket-Signature` is lowercase hex HMAC-SHA256 of `${timestamp}.${rawBody}`, no `sha256=` prefix. A `speakers.labeled` event arrives right after the webhook is created, so filter on `event` before queueing work.

- **Recency search without a query returns full transcripts** - `search_pocket_conversations_timerange` with only a date filter dumps every transcript in the window: a 2-day window gave 363K characters and overflowed the tool output limit. Keep the window to hours, or pass a query. `recordingDate` is the recording start time (UTC), not upload time.

- **Transcript is readable before the summary webhook** - `transcription.completed` fires and the full transcript is available through MCP while `summary.completed` (the usual receiver trigger) has not fired yet. Recordings from earlier days can also finish processing late and fire in between. Anything keyed to "the next `summary.completed`" can catch the wrong recording; when you need a specific meeting, find it by `recordingDate` and title and read it directly.

- **Keyword search overflows and misses fresh calls** - `search_pocket_conversations` with a query ("<client> <person> call") returned 266K characters and none of the 4 hits was the call from 3 hours earlier. Find a recent call in recency mode with a tight `recordingDateAfter` (the `recordingTitle` names the person), then pull it with `get_pocket_conversation`, which also returns a signed MP3 URL valid for 1 hour (download it right away).

- **Long calls overflow `get_pocket_conversation` too** - A 90 min call came back as 121K characters and hit the tool output limit, so the saved result file is the only copy. Do not read it raw: parse it with a short Python snippet that walks the JSON for `transcriptSegments` and writes `[mm:ss] speaker: text` lines to a file, then read that file in chunks. The same snippet works on the recency-mode dump, which carries the segments for every recording in the window (tag each output file with `recordingId`).

- **A recording still processing is listed with an empty transcript and a generic title** - One came back as "Conversation on <date> at <time>" with zero content; fetched again by ID later it had a real title and a full transcript. An empty or generically titled hit is not proof the call has nothing: note its `recordingId` and re-fetch with `get_pocket_conversation` before concluding.

- **Auto-generated titles can name the wrong party** - A 6 min phone call was titled with the names of two other parties. When hunting a specific call, filter the window by keywords in `transcriptSegments` (names, brand, topics), never by title.

- **Share links (`app.heypocket.com/app/share/<code>`) are a JS app** - WebFetch/curl get only an empty shell. The recording JSON (title, duration, transcript segments, speakers) is at `https://production.heypocketai.com/api/v1/share/s/<code>`, no auth. A share code is not searchable by the MCP; match it by recording id.

- **MCP can fail at startup while the REST API works** - The stdio MCP timed out on Claude Code startup (30 s connect timeout) with the internet up. Fallback: curl the public API with the API key: `GET /public/recordings?limit=5` for the latest, `GET /public/recordings/:id` for transcript segments + summary, `GET /public/recordings/:id/audio-url` for a signed S3 MP3 URL (`/audio` and `/download` are 404).

- **Transcript gaps are usually pauses** - A 7 s hole between segments, re-run through local whisper (large-v3-turbo), held no extra words. Do not assume missing details (time, address) hide in gaps; ask the person.

- **`/public/search` does not find recordings by person** - It returns transcript fragments (`relevantMemories`) by semantic similarity plus the user profile, so "meeting with <person>" brought unrelated lines. Find recordings through your own notes or the listing, then work by id.

- **Old recordings can disappear** - `audio-url` for a two-week-old recording answered 404 `RECORDING_NOT_FOUND`. Keep your own copy of anything you may need again.

- **Pocket's in-room audio is its own acoustic world** - Speaker voiceprints built from phone or WhatsApp audio barely match in-room recordings (see `AI/pyannote.md`); enroll speakers from Pocket audio.

- **A LaunchAgent-based webhook receiver stalls silently when its user has no GUI session** - A LaunchAgent only starts inside its user's `gui/<uid>` launchd domain, so a receiver running as one user never starts after a reboot with another user at the console, and deliveries just wait. Process a stalled delivery by hand elsewhere, and take it out of the queue first to avoid a duplicate.

- **A desktop-app recording can capture only the remote side** - One call had only the other party's voice; the local mic was absent, so what we said is lost. Check the input before an important call.

- **Pocket can re-deliver old recordings under new ids** - About 70 old recordings came back through `summary.completed` with new recording ids and timestamps, and a receiver that deduped on id transcribed them all again. Fix: have webhook arrivals only land in an inbox and run processing on demand.

- **The last LLM step of a multi-stage run fails on a flaky network, and a rerun is cheap** - A headless `claude -p` call died with `API Error: Can't reach the API server ... (ENOTFOUND)` while a plain `curl` to the API host still answered, so test with a one-line `claude -p` before rerunning. Cache every upstream stage's raw output: a rerun then redoes only the failed step. Piping the script through `tail` hides its exit code: check that the output files exist.

## Conclusions / best practices

- Pocket captures, your own pipeline routes. A workable recipe: transcribe the raw audio yourself (cloud speech to text with diarization, a local Whisper as second opinion, voiceprints to name speakers) and ignore Pocket's own summary and transcript. Keep business routing in your own agent, which reads the raw transcript.
- Use `summary.completed` as the trigger. Its payload carries the summary markdown, action items and transcript in one delivery. Delivery is at-least-once with an HMAC-SHA256 signature over `{timestamp}.{rawBody}`, so dedupe on recording id (and see the re-delivery scar above for what id dedupe misses).
- Spoken labels help extraction: "Decision:", "Action item: <person> <task> by <when>", "Risk:". Put the business name first in a memo.
- Recordings hold sensitive internals. Never expose the API key to an internet-facing agent host.
