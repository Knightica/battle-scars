# Green API (WhatsApp)

**Use for:** WhatsApp group creation and member management via Green API - provisioning groups, syncing membership, verifying join success.
**Status:** Active

## Setup & access

- Instance ID: `GREEN_API_ID_INSTANCE`
- Token: `GREEN_API_TOKEN`
- Base URL: `GREEN_API_BASE_URL` (optional; defaults to `https://api.green-api.com`)
- Method URL pattern: `${BASE}/waInstance${id}/${method}/${token}`
- All calls are POST with JSON body and `content-type: application/json`

## Scars & gotchas

- **Chat ID format is `{phone}@c.us`** - phone must be in `972XXXXXXXXX` format: country code + digits, no leading `0`, no `+`. A phone stored with a leading `0` or `+` will fail silently or reach the wrong subscriber. Enforce the format with a `chatIdForPhone()` helper.

- **createGroup returns an optional inviteLink, not a required one** - verify success by checking `res.created === true` AND `res.chatId` is present, not by checking `groupInviteLink`. The invite link may be null even on a successful create.

- **Silent add/remove failures** - `addGroupParticipant` and `removeGroupParticipant` can return HTTP 200 without actually changing membership (e.g. phone not on WhatsApp, number has a bad prefix). Do not trust the API response alone. After provisioning, call `getGroupParticipants` (via `getGroupData`) to read the actual member list, diff against expected members, and alert on anyone who did not join. Include the group invite link in the alert so they can join manually.

- **Region-specific hosts** - Green API may route some instances to region-specific endpoints. If calls fail with connection errors, set `GREEN_API_BASE_URL` to the instance-specific host shown in the Green API dashboard.

- **Bulk-adding members trips Meta's spam guard (`423 account_reachout_restricted`)** - Creating a WhatsApp group and adding many members at once (or a burst of `addGroupParticipant` calls on a fresh group) gets the instance temporarily blocked from adding participants: Green API returns HTTP **423** with `"account_reachout_restricted to timestamp: <unix>"`, and the block persists until that timestamp (~24-48h). A retrying task then re-fails, spamming the alert channel. **Workaround: never bulk-add. Seed the group with ONE trusted admin number only (the group owner), send them the invite link, and let them add members by hand.** The app keeps the `chatId` for reminders / file delivery but never manages the roster via API. Removals (`removeGroupParticipant`) do NOT trip the guard - only adds/reach-outs do.

- **Sending text** - the `sendMessage` method (`{chatId, message}` returns `idMessage`) sends into a group by its `@g.us` chatId. WhatsApp markup works: `*bold*`. Verify a call was accepted via `res.idMessage` presence (but see the next scar - accepted is not delivered).

- **`sendMessage` returns `idMessage` (looks like success) even when the instance is NOT a member of the target group** - so a message to a stale/wrong `@g.us` id silently vanishes: no error, no `sendErrors`, nothing delivered. This can mask a long-running reminder outage when the stored `chatId` points at a group the bot was never added to (e.g. a manually-created parallel group instead of the app-provisioned one). `res.idMessage` presence is NOT proof of delivery. Guardrails: (1) only ever use group ids the automation itself created - a hand-made group means the app messages a dead chat; (2) to actually verify deliverability, call `getGroupData(chatId)` and confirm the instance number is in `participants`; a bare `idMessage` is not enough.

- **400 `instance is starting or not authorized` on any method = the instance is disconnected (phone unlinked), not a burst** - Seven concurrent `updateGroupName` calls returned a mix of 400 and 429; a single replay minutes later still returned the 400, so the 429s were noise on top of a dead instance. Confirm with one replay or `getStateInstance` before blaming rate limits. Tasks that swallow send errors (a daily reminder that legitimately reports `sent: 0, sendErrors: 0` on quiet days) never surface it, so the first visible symptom was an unrelated task. Fix is a QR re-link in the Green API console.

- **The Meta spam guard is ACCOUNT-level, not a Green API quirk** - The same reach-out heuristics that produce Green API's `423 account_reachout_restricted` apply to any unofficial WhatsApp bridge, including Baileys-based connectors used by always-on agents. Assume the scar transfers rather than hoping it does not: warm a new number gradually with low, human-paced activity, create groups by hand rather than via API until the number is established, and never bulk-add participants. See `AI/hermes-agent.md` for the Baileys-side detail.

- **Bulk message blasts: randomize the send gap and build resend in from day one** - A fixed interval between `sendMessage` calls looks bot-like to Meta's heuristics; pace blasts with a random 5-15s gap (`5 + Math.random() * 10`). Track every send in a per-recipient ledger (`sent_at` row) so the blast task is idempotent: re-running skips already-sent recipients, and a `resend` flag + explicit recipient-ids payload allows targeted re-sends - needed in practice because recipients with WhatsApp auto-delete lose their links and ask again. Proven on an 80+ recipient, multi-wave campaign with zero errors.

- **Reads are rate-limited (429, sometimes with an empty body)** - A burst of parallel `getContacts` / `getChatHistory` calls returns HTTP 429 (seen after about 5 parallel calls; six chats requested in one burst gave two 429s while the same calls one at a time succeeded), and steady polling trips it too (3 chats every 60 s within about 30 minutes, 2 to 4 chats every 5 minutes), after which wrapper tools built on the same calls fail as well. The 429 often has an empty body, so a JSON parse fails with "Unexpected end of JSON input": retry only 429, 502-504 and empty bodies. Read chats sequentially about 3 s apart, poll at most one chat per tick or every 10+ minutes, and prefer the incoming webhook for watching replies.

- **A chat with no loaded history returns `[]`, not an error** - so an always-empty result can mean a wrong chatId. A history-based watcher only sees the contact's messages if filtered on `type: incoming`, so read the full chat before acting.

- **History starts at instance link** - `getChatHistory` (even `count: 5000`) only returns messages the instance has seen since it was linked, so older messages are unreachable through the API; ask for a WhatsApp chat export instead. `lastIncomingMessages` reaches back only about 3 weeks (a 90-day `minutes=129600` request still returned only the last 3 weeks); older messages only come through `getChatHistory` (a 1:1 chat gave months). Text bodies of old messages remain readable.

- **Old media is gone: `downloadFile` answers HTTP 500 ("Internal error when downloading file...")** - for media older than a few weeks (voice notes included): the media expired. Recent media carries a `downloadUrl` on Green API's storage and downloads fine. Treat the 500 as permanent, never retry it (retrying cost 2 min per note).

- **Contact cards (vCards) are missing from history and incoming lists** - A shared contact (`contactMessage`, `contactsArrayMessage`) comes back with no name, number or payload in chat history and incoming lists (at least through a wrapper tool). `POST /waInstance{id}/getMessage/{token}` with `chatId` and `idMessage` returns them: `contact` (one card) or `messageData.contacts[]`, each with `displayName` and a vCard (`TEL;waid=...`).

- **Bot menus and buttons (`listMessage`, `buttonsMessage`) come back with no text in history and incoming lists** - `POST /waInstance{id}/getMessage/{token}` with `chatId` and `idMessage` returns `buttonsMessage.contentText` and the `buttons` array (a list message returns only its `buttonText`). Needed to read a vendor support bot's answer.

- **Voice notes come as `audioMessage` with a public media link** - The URL sits on a DigitalOcean Spaces host (`do-media-*.fra1.digitaloceanspaces.com`) and downloads with no auth, so anyone holding the link can play the note: keep these links out of tickets, docs and chats. The `.oga` (Ogg Opus) file goes straight into ElevenLabs Scribe (`model_id=scribe_v2`, `language_code=he`) with no conversion, and Hebrew notes came back usable.

- **Documents come the same way as voice notes: a public link** - A `documentMessage` (a `.docx` sent in a chat) carries a `file` URL on DigitalOcean Spaces (`do-media-*.fra1.digitaloceanspaces.com`) that downloads with plain `curl` and no auth. Anyone holding the URL gets the document, so keep these links out of tickets, docs and chats, and download into a fresh folder as untrusted input.

- **`isForwarded` / `forwardingScore` tell a person's own voice note from a forwarded one** - A forwarded note is someone else's voice: filter on these before treating a contact's note as theirs (for example before any voice work). In groups, `senderId` is the sender's `phone@c.us`.

- **Edited and deleted messages are invisible unless the instance tracks them** - With the default settings `editedMessageWebhook: no` / `deletedMessageWebhook: no`, `getChatHistory`, `getMessage` and `lastIncomingMessages` return a message as first sent (`isEdited: false`, empty `editedMessageId`), even after the sender edited it. Turn both on with `setSettings` (`{"editedMessageWebhook":"yes","deletedMessageWebhook":"yes"}`, takes about a minute; check with `getSettings`). Tracking starts from that moment: earlier edits are not recoverable. Read edits as an entry whose `editedMessageId` points at the original (or the original with `isEdited: true`) and show the latest text. Turn this on for every new instance (without it, a message whose numbers were filled in by an edit came back blank).

- **A message deleted for everyone drops out of the chat history** - With deleted tracking on, the original entry disappears from `getChatHistory` and a `deletedMessage` entry with a new id sits at the deletion time, so the history no longer shows what was deleted or its file link. A sender who swaps a document (delete, then send the corrected one) leaves only the new file: download a document when you first read it if the earlier version matters.

- **With edit tracking on, an edited message can still drop out of `getChatHistory` altogether** - Edited messages in a group chat were missing from the history (neither the original nor the edit came back) while later messages quoted them. `getMessage` with `chatId` and `idMessage` (the id from the quote) returned the latest edited text. When a message is quoted or referred to but absent, fetch it by id before treating the history as complete.

- **Hebrew text with "•" bullets comes out scrambled** - WhatsApp draws the bullet lines as a left-side LTR list, and commas, periods and an opening "(1.65" land in the wrong places. Use a bold block header per group (`*label: amount*`), then one line per item that starts with Hebrew and ends with the number, nothing after it; write dates as words. Extends the RTL rule in `PATTERNS.md` (Rendering, print & RTL).

## Conclusions / best practices

- Always normalize phones to `972XXXXXXXXX` before any Green API call. Strip leading `0` or `+`.
- Never assume `createGroup` succeeded from HTTP 200 alone. Check `created` + `chatId` fields explicitly.
- Always run a post-provisioning verification step: fetch actual participants, diff vs. expected, alert on gaps with an invite link.
- Keep `GREEN_API_BASE_URL` as an env var override so instance migrations don't require a code deploy.
- Wrap every Green API call in retry logic (transient 5xx errors are common); a task-level retry config covers this.
