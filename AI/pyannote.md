# pyannoteAI

**Use for:** Speaker diarization and speaker identification by voiceprint over a REST API, to put names on speakers in meeting recordings.
**Status:** Active

## Setup & access

- Dashboard `dashboard.pyannote.ai`, one team per account. API key with Bearer auth, base `https://api.pyannote.ai/v1`.
- Jobs are async: `POST /identify`, `/diarize` or `/voiceprint` returns a `jobId`; poll `GET /jobs/{id}` until `succeeded`. Output is deleted 24 h after completion, so store voiceprints yourself.
- Audio by URL: a presigned S3 URL works (Pocket's `audio-url`), or upload with `POST /media/input` (`media://<key>`) and a PUT to the returned URL.
- Developer plan list prices (USD, late 2026): $19/month minimum usage, identification $0.172/h, diarization $0.132/h, voiceprint $0.018 each, 20 s minimum per job. Set a monthly budget under Limits (alerts are a percent of that budget).

## Scars & gotchas

- **`match` can be null even at a score of 90** - With `matching.threshold` and `exclusive: true`, `voiceprints[].match` came back null for a speaker scoring 90 on one voiceprint. Decide matches yourself from `voiceprints[].confidence` (best score first, one voiceprint and one person per speaker) and place the names on the `diarization` turns.

- **Voiceprint objects take only `label` and `voiceprint`** - Extra fields kept in your own file (`source`, `enrolled_at`) make `/identify` fail with HTTP 400 "property ... should not exist", and a pipeline that treats the engine as optional silently loses all names. Map to `{label, voiceprint}` first.

- **Acoustics decide the score** - A voiceprint from a WhatsApp voice note scored 82-86 on phone calls but 34-43 in in-room meetings (recorder on the table). Built from the same kind of audio the pipeline processes, the same person scored 87-90. Enroll from production audio, or keep a second voiceprint per acoustic condition with its own label (`Name [room]`) and strip the tag when naming.

- **False matches reach the mid 70s on phone audio** - An unenrolled caller matched an enrolled person at 67, one enrolled person matched another at 76, two other speakers in a room 69. True matches were 82-90. Use 80 as the bar, and let the content of the conversation overrule a name.

- **A false match can reach the 80 bar on phone audio** - On a 12 min phone call the caller was matched as another enrolled person at 80, while the caller's own voiceprint (built from a different kind of audio) scored 28 on the same call. The score alone cannot name a phone speaker: check it against who is addressed by name in the transcript, and enroll a phone-audio print for people who call often.

- **The trial allows 10 voiceprints** - The 11th job returns 402 "Insufficient credits and no active subscription"; deleted and re-enrolled prints count again.

- **Pass `model: "precision-3"` explicitly** - It is opt-in until it becomes the default.

- **Talk time comes from diarization, not transcript turns** - To measure how long someone speaks, sum their `diarization` segments (voiced speech only): 4:50 on a 14 min 1:1, where the transcript turn spans for the same speaker summed to 6:28 (pauses and the other voice's interjections included). For a clean single-voice clip, also subtract the other speakers' overlapping segments (290 s became 277 s).

## Conclusions / best practices

- Enroll from a 1:1 meeting: identify with the voiceprints you have (the host), take the unclaimed speaker, cut about 25 s of non-overlapping speech, enroll, and keep the voiceprint only if it recognises the person in a second, independent meeting.
- Voiceprints are not stored server side: send them with every identify request. Keep the set to people who can plausibly be recorded; fewer prints, fewer false matches.
