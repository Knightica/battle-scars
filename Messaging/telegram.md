# Telegram

**Use for:** Invoice-filing bots, run-failure alerts on background-job projects, ad-hoc operational pings.
**Status:** Active

## Setup & access

- Bot token: `TELEGRAM_BOT_TOKEN`
- Invoice group chat ID: `INVOICE_GROUP_CHAT_ID` (negative -100... supergroup)
- Alert chat ID: `TELEGRAM_ALERT_CHAT_ID` (negative -100... supergroup)
- Bot must be a member of the target group before it can post or react
- Telegram Bot API base: `https://api.telegram.org`

## Scars & gotchas

- **Reactions fail in basic groups** - `setMessageReaction` only works in supergroups (chat_id prefixed -100...); basic groups silently reject it. Migrate a basic group to a supergroup before wiring reactions. The thumbs-up emoji (U+1F44D) is on Telegram's whitelisted standard-emoji list; custom/animated emoji require Telegram Premium and will fail for standard bots.

- **getUpdates with no offset pulls everything buffered (~24h)** - messages older than ~24h are dropped by Telegram and are not recoverable via polling. No dedup database is needed if your downstream storage already dedups: e.g. a Drive filename match keyed by `file_unique_id` is the dedup layer, so running the task twice on the same update window is a no-op.

- **Old messages are gone from `getUpdates`, but the bot can still recover their files with `forwardMessage`** - The queue keeps ~24h; anything acked or older cannot be re-read. `forwardMessage` from the group to a scratch chat returns the full Message (document/photo with `file_id`, `file_unique_id`, `file_name`, plus `forward_origin.date`), then `deleteMessage` removes the copy (bots may delete their own outgoing messages, private chats included). Used to re-file invoices a daily task had acked without uploading. Note the forwarded copy is `from` the bot, so a pipeline that filters `from.is_bot` will not pick it up by itself.

- **Telegram itself can stall for minutes** - once, `getFile` timed out on every call for about 10 minutes while `getUpdates` returned 502 after about 17 s. A batch that downloads files must survive this: per-call hard caps, a breaker after a few transient failures in a row, and a later retry, never a fixed retry ladder per item.

- **The Bot API blips around 01:10 UTC** - two nights running `getUpdates` answered 429, then 502, then hung past a 15 s timeout across all three job attempts, and recovered by the next 5-minute slot. A frequent poller must treat timeout/429/5xx as a skipped cycle and only advance its offset on success; nothing is lost because Telegram keeps unacknowledged updates for 24h. Bonus: `file_id`s captured months earlier still download via `getFile`, so a stuck row can always be replayed.

- **file_unique_id is the right stable key, not file_id** - `file_id` can change across bot API versions. `file_unique_id` is stable for the lifetime of the file. Use it as a deterministic filename prefix (`${file_unique_id}__${original_name}`) so re-runs are idempotent and storage never accumulates duplicates.

- **Albums arrive as separate messages sharing `media_group_id`, sometimes across two polls** - Merge by `media_group_id` and wait a few seconds before processing, or each picture becomes its own job. Bot API file downloads stop at 20 MB (`getFile` fails "file is too big").

- **Supergroup chat IDs are large negative numbers** - format is `-100XXXXXXXXXX`. Store as Number (not string) for comparison; string comparison can silently mismatch when the leading `-` is dropped or the ID is truncated. When a group is converted from a basic group to a supergroup its id changes shape entirely (short negative to `-100...`); auto-forwarding from the old group can mask the stale value, so verify the stored id after any migration.

- **sendTelegramAlert must be non-fatal** - if the alert itself errors (network blip, wrong chat ID), the parent task should log and continue. Never fail a business-critical job because alerting failed.

- **Reaction rate limit - ~20 per burst then ~30s cooldown** - Telegram enforces approximately 20 reactions per chat per burst; exceeding it returns a 429, which is non-fatal. Backfill pattern: ~300ms inter-message gap, send 20, wait for cooldown, send remainder. A clean implementation throws a typed `TelegramRateLimitError` carrying `retry_after`; the sender backs off via a checkpointed wait (zero compute cost) and retries.

- **Bot reactions - check-mark and cross-mark emoji are explicitly rejected** - the standard-emoji whitelist excludes every check-mark variant (U+2705, U+2714, U+2611) and the cross mark (U+274C). Thumbs-up (U+1F44D) is the correct bot reaction for a success path, thumbs-down (U+1F44E) for failure. Code sending a check mark gets `REACTION_INVALID` / Bad Request from the Bot API.

- **Supergroup conversion changes the chat id** - a group that starts as a basic group and is converted to a supergroup mid-session receives a new id. Stored chat ids must be updated immediately after conversion; the old id stops receiving bot traffic.

- **Route task failures to the alert chat via an `onFailure` hook** - wire all background-task failures to a dedicated alerts supergroup via `onFailure` in your job config. The alert target must be a supergroup (not a basic group) for bot posting to work.

- **Bots can't read messages sent by other bots (getUpdates)** - a bot polling `getUpdates` does not receive messages posted by another bot in the same group. So you can't verify "did bot B's alert land?" from bot A's getUpdates; confirm via the sending platform's execution logs or a human eyeball. This bites any health-check bot that tries to read another bot's alerts.

- **HTML-format bot alerts with `parse_mode: HTML`** - for nice alerts (bold labels, monospace values, a copy-able code block), send with `parse_mode: HTML` and tags `<b>`, `<code>`, `<pre>`. Always HTML-escape any dynamic value (`&` to `&amp;`, `<` to `&lt;`, `>` to `&gt;`) or a stray char in an error message will make Telegram reject the whole send.

- **A Markdown-only wrapper tool cannot send real HTML** - for nested `<b>`, `<a href>` and `<code>` post to the Bot API directly with the bot token and `parse_mode: "HTML"`. `getChat` on a candidate chat id returns the title when the bot is a member.

- **Capturing a group's chat id when the bot has Group Privacy ON (the default)** - a privacy-on bot in a group only receives messages that are commands addressed to it or that @mention it, so a plain "hi" posted in the group never reaches `getUpdates` and you cannot read the group's chat id from it. The poll comes back empty even though the bot is a member, which reads as "the bot isn't in the group". To onboard a bot to a new group: add the bot, then either post `/<cmd>@<botusername>` (an explicit mention always reaches it) or rely on the `my_chat_member` add event. Crucially, **`getUpdates` EXCLUDES `my_chat_member` by default** - pass `allowed_updates=["message","my_chat_member"]` or you poll an empty result. A fresh basic group returns a `-<digits>` id (not `-100...` yet); it changes on supergroup conversion (see above). Also check `getWebhookInfo` first: a webhook set on the bot drains `getUpdates` to empty.

- **`allowed_updates` sticks per bot, across every `getUpdates` caller** - Telegram remembers the last `allowed_updates` list sent to a bot and applies it to all later calls, whoever makes them. When two pollers share one bot (a background-job collector reading group photos and a listener handling inline-button taps), one passing `["message"]` silently filters `callback_query` out for the other. Every poller of a bot must pass the same full list.

- **A bot cannot resolve a user id from a phone number or name** - It learns a user's numeric id only when that user writes in a chat the bot is in, or when it lists admins (`getChatAdministrators`). A member with no public username and no messages in the bot's chats cannot be tagged; a `text_mention` needs the id. Fix: have the person send one message in the group.

- **A bot's OWN outgoing messages never appear in its getUpdates, so alerts sent straight to a DM via a dedicated bot are an unmonitorable channel** - if a background job wires failure and non-failure alerts through a bot straight to a personal DM (no group), neither a separate health-check bot nor the alerting bot's own getUpdates can read what it sent: getUpdates only carries INBOUND updates. Consequences: (1) a health-check must query the source system directly (job run status AND run output, e.g. a filter on the output field for a specific alert marker) rather than trying to read the alert off Telegram; (2) if you want alerts to be machine-auditable, post them to a group the auditing bot is also in, or log the alert condition in the run output.

- **A bot never receives its own messages via `getUpdates`** - to feed a bot-polled pipeline, post with `sendDocument` and write the row yourself from the send response (`file_id`, `file_unique_id`, `message_id`). About 17 rapid uploads to a supergroup hit 429 (`retry_after` ~30 s): pace about 4 s per file. If the send response is lost, `editMessageCaption` on the bot's own message id returns the full Message incl. the document. Python urllib may fail with `No route to host` (IPv6): force IPv4.

- **A file posted by one bot cannot feed another bot's poller** - post it with the poller's own bot and write the row yourself. Also, `curl -F "document=@path"` silently fails on a comma in the path (curl reads it as a file list): copy to a plain path and set `;filename=`.

- **A webhook bot cannot be polled: `setWebhook` and `getUpdates` are mutually exclusive per bot** - While a webhook is set, `getUpdates` returns 409, so a bot fed by a webhook (a serverless function in front of a job runner) must not share a token with any poller, and vice versa. Pass `secret_token` to `setWebhook` and reject requests whose `X-Telegram-Bot-Api-Secret-Token` header does not match; pass `drop_pending_updates: true` when switching from polling so old test messages do not replay into the new handler. Give the job trigger an idempotency key of `tg-<update_id>` because Telegram retries any non-200.

- **Two pollers on one bot steal each other's updates, and inline buttons need a receiver for `callback_query`** - Each poller confirms the offset, so the other never sees those updates. A bot with buttons on a webhook can no longer be read by polling tools. `callback_data` is capped at 64 bytes: use short codes like `a|<itemId>|1`.

## Conclusions / best practices

- Always use supergroups (not basic groups) as bot targets. Migrate before wiring reactions.
- Key dedup on `file_unique_id` not `file_id`. Filename pattern: `${file_unique_id}__${original_name}`.
- Store chat IDs as Number. Verify the -100... prefix is present after any group migration.
- Wrap all `sendTelegramAlert` calls in try/catch and swallow errors. Alert failure must never propagate.
- Run `getUpdates` with no offset to pull the full buffer; ack the offset after processing so the buffer shrinks each run.
- A bot only receives group document/photo messages via `getUpdates` if Group Privacy is OFF (BotFather -> Bot Settings -> Group Privacy -> Turn off) or the bot is a group admin. Also, bot-sent files are skipped by any `is_bot` filter, so end-to-end test files must come from a human account.
