# Monday.com

**Use for:** CRM board read/write, lead and contact management, status updates, column value mutations, scheduled-task tracking
**Status:** Active

## Setup & access

- Monday API tokens are account-scoped. A token only sees the boards in the workspace it belongs to. To reach a separate Monday account (e.g. a client's own workspace), wire a separate API token and a dedicated MCP instance keyed to that account's token.
- Recommended CRM pattern: separate Contacts board + Leads board. Do not merge them into one.
- If you store phone numbers, pick one canonical format and normalize on write. A common choice is digits-only country-code text (e.g. `972...`, no `+`). All lookups must normalize to the same format before calling `items_page_by_column_values`.
- `board_relation` columns are silently ignored in `create_item` mutations. Set them via a separate `change_column_value` call after the item is created.
- Mirror columns return `text: null, value: null` in GraphQL. The real value lives only in `display_value`. Add `... on MirrorValue { display_value }` to your fragment and fall back to it in the mapper.

## Scars & gotchas

- **`duplicate_board` (`duplicate_board_with_structure`) preserves column AND group ids** - column-id config can carry over verbatim from the source board. The duplicate lands next to the source board (wrong folder if the source was archived); move it with `move_object`. Verified live: `duplicate_board(board_id, duplicate_type: duplicate_board_with_structure, board_name, folder_id)` gives an empty board in the folder with the same group ids and column ids (status labels too), so a per-edition board only changes the board id in code.

- **Dashboards can only bind boards at creation** (`create_dashboard` with `board_ids`); there is no API to attach a board to an existing dashboard - widgets on an unbound dashboard render "Connect boards to get started". Recreate instead of patching.

- **No `dashboards` query in GraphQL** (`API-Version` 2024-10, 2025-04, 2025-07 and 2025-10 all answer "Cannot query field dashboards"), so widgets cannot be listed, edited or deleted by API. Deleting a column a widget is bound to leaves a dead tile that only the UI can remove; create the replacement with the MCP `create_widget` (it accepts a mirror column as the z-axis of a stacked chart). `get_board_items_page` reports mirror values as "Column value type is not supported", the same null-mirror rule as GraphQL.

- **`create_board` drops the new board at the workspace root, not in a folder** - Run `move_object` (objectType Board, parentFolderId) in the same step. Dashboards move the same way with objectType Overview. **Status columns from the API:** `create_column` with `columnSettings` `{"labels":[{"id":0,"label":"Pending","color":"working_orange","index":0}, ...]}`; the `id` is what `{index: N}` writes target, so set ids 0,1,2 deliberately (shape from an early board; the strict-schema scar below is the one verified to create columns). Groups created in sequence stack newest on top (reverse order).

- **`create_group` with `position_relative_method: after_at` ignored the anchor** - Groups landed in reverse; reorder afterwards with `update_group(group_attribute: relative_position_after)`.

- **Moving a board between folders (`update_board_hierarchy`) only exists from API-Version `2025-10`** - On `2024-10` through `2025-07` the API answers `Cannot query field "update_board_hierarchy" on type "Mutation"`, which reads like a missing permission. Send header `API-Version: 2025-10` (or newer): `mutation { update_board_hierarchy(board_id: X, attributes: {folder_id: Y}) { success message } }`.

- **Positioning a board next to another (`update_board_hierarchy` position) on API `2025-10`** - the field names are `position: { is_after: true, object_id: "<board id>", object_type: Board }`. The MCP `move_object` tool sends `position_is_after` / `position_object_id` / `position_object_type` and the API rejects it (`Field "object_id" of required type "String!" was not provided`), so position with a raw GraphQL call.

- **Archiving a board is API-only** - the MCP has no archive tool; `mutation { archive_board(board_id: <id>) { id state } }` on API-Version 2024-10 returns `state: archived` (reversible from the dashboard). Check `items_count` first and archive only empty or finished boards.

- **`archive_group` answers `archived: false` even when it worked** - On API-Version 2024-10 the flag in the mutation's response is stale. Confirm by reading `boards { groups { id title } }` again: archived groups drop out of the list.

- **Checkbox columns don't filter on `[true]`** - Querying `items_page(query_params: {rules: [{column_id, compare_value: [true]}]})` against a boolean/checkbox column returns **zero items** even when rows are checked, no error, just a silent empty set (this once produced a false "0 conversions" scare mid-event). The checked value is stored as `{"checked":true}` and the display `text` is `"v"`. Reliable path: don't server-side filter checkboxes, page the board and filter client-side on `column_values.value` containing `"true"` (or match `text == "v"`). Reading a single row's checkbox is fine; it's the `query_params` rule that misbehaves.

- **Per-field rate limit surge** - When many child runs hit a single-column mutation (e.g. a status setter) concurrently, Monday's per-field rate limit fires. The 429 arrives as HTTP 200 with `extensions.retry_in_seconds` in the body, not as a real HTTP 429. Runs sleep inside the `gql()` retry loop honoring that field; wall times balloon to 1-3 min while compute stays at ~290-416ms (resilience working, but expensive). Fix: add a queue with `concurrencyLimit: 2-3`, replace any `setTimeout` in retry helpers with `wait.for`, and debounce by a stable per-entity key with a 5s window.

- **Cron collision FIELD_LIMIT_EXCEEDED** - Two crons firing at the exact same minute (e.g., `0 * * * *` and `*/15 * * * *` both at :00) can hit Monday's per-field `items_page` concurrency limit and surface `FIELD_LIMIT_EXCEEDED`. Fix: stagger crons so they never share a fire minute (e.g., use `:02/:17/:32/:47` instead of `*/15`). Also bump `maxAttempts` on the parent.

- **Token scoping (multi-account)** - Monday API tokens are account-scoped. A token for one account cannot see another account's boards. For any multi-account engagement, run a dedicated MCP instance per account. One session can hold both MCP instances simultaneously.

- **Soft-skip rule (crons vs webhooks)** - Async cron tasks must wrap their top-level Monday read in `try/catch` and return `{status: "skipped", reason: "monday_unavailable"}` on Monday API errors. This suppresses `onFailure` alert spam during outages (a ~1.5h API outage once triggered ~85 alerts). Webhook-triggered tasks must NOT be wrapped, because upstream systems (n8n, invoicing, chat platforms) will retry on failure. Monday is optional for crons; it is critical for immediate webhook flows.

- **Contacts vs Leads dedup** - Dedup by Contact, not by Lead. One Contact can have many Leads across funnels. A webinar-style signup adds a note only when a duplicate Contact is found (a separate attendance board can track repeats). A direct funnel may always create a new Lead even when the Contact already exists, because each funnel entry is independently tracked. (Note: the exact policy is business-specific, see the 1-Contact-1-Lead variant below.)

- **Phone normalization for lookups** - Normalize all phones to a single canonical format (e.g. digits-only `972...`) before any `items_page_by_column_values` search. Monday's phone column stores text exactly as written; raw phone strings with `+` or spaces will not match if the stored value has none.

- **Backfill new columns atomically** - When a new column is added to a live board (e.g., a label column), backfill all existing rows in one script run via the Monday MCP. At a few hundred rows the MCP completes in ~1 min. Verify 0 failures before treating the column as canonical.

- **board_relation silently ignored on create_item** - Passing a `board_relation` column value inside `create_item` does nothing and returns no error. Always issue a separate `change_column_value` mutation after the item is created to set the relation.

- **`create_item` column_values write formats are strict per type** - Wrong value shapes fail silently or error; a plain string for an email or phone column fails the whole create with a generic `invalid value`. `long_text` needs `{text: "..."}` (a bare string is rejected). `phone` takes `{phone: "<number>", countryShortName: "<ISO code matching the number>"}`: digits only (no + or spaces) was verified live, and a `+`-prefixed number with `IL` also worked on another board. `location` needs `{lat, lng, address}` - address alone does not render without lat/lng. `email` needs `{email, text}`. Status/label columns take `{label: "<exact label text>"}` (label text is fragile, see the label-id scars below); pass `create_labels_if_missing: false` so a typo cannot spawn a junk label. Preview the exact payload (dry-run) before any bulk push.

- **`create_item` fails when a dropdown value names a label the board does not have** - A dropdown label that did not exist on the board failed the whole call and created nothing; the same call without the dropdown went through. Create the item without it, then set a label that exists (or add the label on the board first).

- **A people column wants the Monday user id of a real member, not the API token user's id** - `create_item` with `{"personsAndTeams":[{"id":<token user id>,"kind":"person"}]}` failed with `unable to assign person with id`; members' ids work.

- **A people column added later gets a generated id** (`multiple_person_xxx`), not `person`. Never hardcode the owner column id; read it from the board.

- **Mirror column text null** - Columns of type Mirror always return `text: null` and `value: null` in standard GraphQL column_values fragments. The real value is only in `display_value` on the `MirrorValue` union type. Add `... on MirrorValue { display_value }` to every column_values query that may touch mirrors, and fall back to `display_value` in the mapper. Missing this once caused a ~150-recipient messaging batch to fire with zero messages sent.

- **Status writes take the label's id as `{index: <label id>}`, not its display position** - id and position diverge once labels are reordered (id 5 can sit at position 0). Read ids from the column settings first. An older note claimed a `{value: {id: "<uuid>"}}` form; it could not be reproduced and is not in Monday's docs.

- **`get_column_type_info` requires `columnType` even with `boardId` + `columnId`** - omitting it fails validation ("Required"), and the result is only the generic JSON schema for that type, not the board's labels. To read a status column's actual labels use `get_full_board_data` (column `settings.labels`) or `get_board_schema`.

- **items_page_by_column_values ignores board_relation filters** - Querying `items_page_by_column_values` with a board_relation column as the filter silently ignores the filter (or throws) and does not return expected results. Workaround: fetch all items on the board and match in-memory using `linked_items` from the `BoardRelationValue` fragment (`linkedPulseIds`).

- **1 Contact = 1 Lead is a valid alternative policy (business-specific)** - Some CRMs enforce exactly one Lead per Contact across all time. Re-engagement then updates the existing Lead in place: reset status, refresh `date`/`source`/`ad_name`, audit-comment the prior state. When 2+ Leads exist for one Contact, an upsert routine consolidates by a status-rank ordering, protecting won/high-value statuses from downgrade. This directly contradicts the "direct-funnel always creates a new Lead" rule above. Both rules are correct for their respective businesses. Apply per-business, do not generalise.

- **Dedup tiers** - A robust Contact lookup order: phone exact match -> email match -> fuzzy phone (Levenshtein <=1 on last 9 digits) -> create new Contact. The fuzzy tier catches common typo variants without false-positives.

- **Event forms mint duplicate Contacts on every submission** - A sweep of a CRM's Contacts (several thousand rows) found dozens of certain duplicate groups by phone or email, almost all born on event-form days: the same person RSVPs twice and intake creates a second Contact plus Lead each time. Intake must upsert on normalised phone or email before creating. Merging afterwards is expensive: fill empty survivor fields, relink every Lead's `board_relation` to the survivor (the two-way connect column updates both boards from the Leads side), repoint every database table carrying `contact_id`, then delete. Couples who cross-use each other's phone and email chain into one false group; check names before trusting a phone or email match.

- **Contact names may need to be single-script** - Some boards standardize Contact names to one script (e.g. English only). If input arrives in another script (e.g. Hebrew), transliterate before any `create_item` or `change_column_value` write. Decide the policy once and enforce it on every write path.

- **Rotate any token that touches a transcript** - If a Monday API token is ever exposed (e.g. pasted into a chat transcript), rotate it before further production use. First audit every n8n credential and Trigger.dev env var that references it: a blanket rotation without an audit will silently break workflows that use the old value.

- **Recovering a deleted item: API `undo`/`batch_undo` is 403 for service accounts** - `undo_action` (`batch_undo` mutation) returns `USER_UNAUTHORIZED` for the API/service-account user, so you can't programmatically restore a deleted pulse. Two recovery paths: (1) **Reconstruct it** - `get_board_activity(includeData=true)` returns the `create_pulse` entry with the full `column_values_json` (and the `delete_pulse` entry with `action_record_uuid`), so you can recreate the item exactly (new id); (2) **Recycle Bin** - deleted items sit in Monday's UI Recycle Bin and restore with their **original** ids. Don't do both (dupes).

- **Set status/dropdown by `{label:"Text"}` or by label id, never by position** - in raw GraphQL `create_item`/`change_column_value`, `{index:N}` takes the label's id, not its position, and the two frequently diverge (id 5 can sit at position 0); passing a position silently sets the wrong label. `{"label":"Follow Up"}` avoids the mix-up. Checkbox = `{"checked":"true"}`; link column = `{"url":"…","text":"display text"}`. Caveat: `{label}` fails with `ColumnValueException missingLabel` once someone renames or translates the label, see the next scar.

- **Write status columns by label id, never by text** - a board's stage labels were renamed (translated into another language) and every `create_item` with `{label: "New"}` failed with `ColumnValueException missingLabel`, so inbound website leads were lost until fixed. Use `{index: <label id>}` from the column settings, where the number is the label's `id`, not its position. This supersedes the label-text advice above on any board whose labels people can edit.

- **`move_item_to_group` right after a status change can fail with 429 `Failed to lock item id`** while a board automation moves the same item. Read it back and retry once.

- **The status default label (id 5) cannot be created or recolored through the API** - `update_status_column` rejects changes to the default label color, and creating a column with id 5 / `is_done` returned 500 in the first attempts (the strict-schema scar below creates one with id 5 and `is_done: false` fine). Rename it in the UI. Write labels by `{"index": n}`, never by text, since people edit label text and emojis.

- **Status labels can't be safely deactivated or deleted by API** - `update_status_column` (API 2025-10) needs `revision` (read it from `columns{revision}`) and the full `labels` list with every existing label's `id`; a new label must be sent without an id or it fails with "Label ids: N do not exist". Keeping ids preserves item values through renames. Each label requires a `color` from the `StatusColumnColors` enum. That enum lacks older UI colors (dark_pink, australia, eden, mustered, lime_green, soft_black), so resubmitting the list recolors those labels. To merge duplicate labels: move items by API (`change_simple_column_value` with the label index), then delete the empty label in the UI (Edit labels).

- **`create_column` type `status` with custom labels does work, but only with the strict schema** - `columnSettings` must be `{"labels": [ ... ]}` (an array; the UI-style `labels` object + `labels_colors` map is rejected: "must NOT have additional properties, labels must be array"). Each label needs all five keys: `id` (int, 5 = default), `label`, `color` (an integer palette index such as 0 orange, 1 green, 2 red, 4 purple, 5 grey, 7 bright blue, 10 blackish, 109 indigo, 110 dark indigo; a hex string is rejected), `index` (0-based order) and `is_done`. Working example: `[{"id":5,"label":"Pending","color":5,"index":0,"is_done":false},{"id":1,"label":"Done","color":1,"index":4,"is_done":true}]`. A bare `Internal server error` 500 from this call (seen with wrongly shaped `columnSettings`) was most likely a payload in the wrong shape.

- **NEVER delete a CRM item during testing unless verified as a test by EXACT phone/id** - a live production CRM receives real inbound leads at any time; a lead created during a test session may be a genuine customer, not your test. In one incident a real inbound lead (a different number than the tester's) was deleted by inferring "that's probably the test" from timing alone. Only delete items whose phone matches the exact number being tested, or ids you explicitly created as tests. When unsure, ask.

- **Deleting an item silently blanks every connect column pointing at it, and the other board's activity log records nothing** - A CRM dedup relinked Leads and the database but not the event boards; a few dozen participants lost their Contact link (and with it every mirror column fed by it), found only when a filtered WhatsApp blast came up short. Before any Contact merge or delete, repoint every board whose connect column targets the Contacts board; before trusting an event-board audience, count rows with an empty relation.

- **Compliance posture, for when a regulated or professional client asks** - monday.com holds ISO 27001, 27017, 27018, 27032 and 27701, SOC 1 Type II, SOC 2 Type II and SOC 3, is GDPR-compliant since 2018, publishes a DPA with EU and UK standard contractual clauses, and has an appointed DPO. Trust centre: `trust.monday.com`. EU (Germany) data residency is Enterprise-plan only, treat it as optional insurance rather than a compliance requirement, since a signed DPA with EU SCCs already satisfies Israeli cross-border transfer rules too. Useful anchor when selling into a regulated profession (law, medical, accounting): it carries the same core certifications as Microsoft 365, which the client is almost certainly already using.

- **Checkbox columns read back boolean `true`, but writes send the string `"true"`** - `change_column_value` accepts `{"checked":"true"}`; reading the same column returns `{"checked":true}` (boolean) or `{"checked":false}`. A parser comparing `checked === "true"` silently fails for every checked box, accept both boolean and string forms. This nearly made a consent gate block all marketing.

- **Platform outage signature: `500 INTERNAL_SERVER_ERROR` paired with `DOWNSTREAM_SERVICE_ERROR` on every call = a Monday-side incident, not your code** - During one such incident, Monday's own status page confirmed "connectivity issues across the platform" only after failures had already been showing up on our side for about an hour, so don't wait for the status page to go red before suspecting a platform outage. If pollers on Monday-backed flows don't follow the soft-skip rule above, a single outage can produce dozens of failed runs and dozens of alerts, drowning out the one failure that actually matters. Crons: soft-skip on Monday 5xx and alert once per outage, not per cycle. Webhook tasks: keep throwing so the caller retries.

- **Downloading files from a Files column** - the column value is a `protected_static/.../resources/<asset id>/<name>` URL; that `<asset id>` is what `assets(ids:)` (MCP `get_assets`) wants, and it returns a `public_url` (S3, signed, valid 1 hour) that plain `curl` can fetch. No cookie or token needed for the download itself; the signature is the auth.

- **File upload via curl needs the `variables[file]` form field** - `POST https://api.monday.com/v2/file` with `-F 'query=mutation ($file: File!) { add_file_to_column (item_id: N, column_id: "file_x", file: $file) { id } }'` and `-F 'variables[file]=@path'`; a bare `-F file=@path` fails with `Neither map nor variables were found in multipart form`. The GraphQL multipart `map` form works too: `-F 'map={"pdf":"variables.file"}' -F 'pdf=@path'`. Older snippets carry the bare form, so never copy an upload command unchecked. The MCP's `update_assets_on_item` only re-links existing assets, it cannot upload.

- **Owner-level actions need an owner's token or the UI** - A non-owner user can create columns, but `delete_column` returns 403 `USER_UNAUTHORIZED`; moving a board it does not own (`move_object`, also into a folder) and renaming the default group fail the same way. Delete column, status labels, board owners and board moves all belong to an owner.

- **A non-owner user cannot delete or edit updates, not even its own** - `delete_update` returns `User unauthorized to perform action` (`UserUnauthorizedException`) on an update the same token created, and `edit_update` returned `Internal server error`. Get an update right before posting it; to correct one, post a new update and ask a board owner to delete the old one.

- **Webhooks cannot be deactivated through the API, only deleted** - `webhooks(board_id:)` returns `id`, `event` and `config` but never the target URL; `delete_webhook(id:)` is the only write. Record board, event and config (and the URL from the receiving side) before deleting so it can be recreated with `create_webhook`. Webhooks to a retired n8n endpoint keep firing until deleted.

- **Auto-number columns cannot be read through the API** (value and text come back empty). For a ticket number like `T-n`, use a text column and compute max+1 in code.

- **Mapping an account's automations: there is no API for them, read the UI** - Boards expose no automations field; open Automate, then Manage. The header count (`Automate / N`) leaves out integration recipes (webhooks, "Integration for sentence builder feature"), so the Manage list can be longer than the count. A Member's on/off switches on automations someone else owns are disabled, so reading the list cannot toggle them. A recipe whose target board you cannot see shows the bare word "board" instead of its name, which tells you a hidden board exists. `webhooks(board_id:)` works with a Member token and returns only id and event; whether the webhook recipe is on shows only in the Manage list. For a read-only discovery, run the API through a client that refuses any `mutation` before sending.

## Conclusions / best practices

- Always normalize phones to one canonical format (e.g. `972...` digits-only) before any CRM lookup.
- Use a shared `gql()` wrapper that inspects response bodies for `extensions.retry_in_seconds` and sleeps accordingly. Standard HTTP-status-based retry misses Monday's field-concurrency throttling.
- Keep Contacts and Leads on separate boards. Dedup at the Contact level; decide per-business whether multiple Leads per Contact are allowed.
- Cron tasks: soft-skip on Monday errors (no alert). Webhook tasks: throw on Monday errors (let upstream retry).
- Stagger all crons so no two fire at the same minute on the same board.
- For any mutation to a `board_relation` column, always issue it as a second `change_column_value` call after item creation, never inside `create_item`.
- When adding a new column, backfill existing rows in one atomic script before relying on the column downstream.
- Multi-account Monday access requires a separate token and a separate MCP instance per account.
