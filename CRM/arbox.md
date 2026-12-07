# Arbox

**Use for:** Gym member + class scheduling backend - member records, class schedule, coach session reports
**Status:** Active

## Setup & access

- Auth via `api-key` header (value kept in an env var such as `ARBOX_API_KEY`). No OAuth, no Bearer token.
- Base URL kept in an env var (e.g. `ARBOX_BASE_URL`). Location/floor IDs are account-specific integers passed as `location_id`.
- Member and staff records were read-only for a long time (see the 405 scar); `OPTIONS /v3/users` now allows POST and PATCH and the official spec documents both. Leads are fully writable (`POST /v3/leads` and friends). Re-test before assuming either way.
- No staff-create endpoint exists in the public API (`GET /v3/users/allStaffMembers` is read-only; no POST equivalent confirmed as of this writing).

## Scars & gotchas

- **(SUPERSEDED, see the next scar) Public API is read-only for user mutations** - PATCH, PUT, and POST on `/v3/users` all returned `405 Method Not Allowed`. There is no documented or undiscovered staff-create endpoint either. Fixing bad member records (corrupt phones, duplicates) required manual Arbox dashboard edits or a browser-automation flow, no programmatic path existed.

- **The "user endpoints are read-only (405)" scar no longer holds** - `OPTIONS /v3/users` now answers `Allow: GET,HEAD,POST,PATCH`, and the official spec documents `PATCH /v3/users` (`user_id` in the body: `allow_sms`, `allow_email`, `assignee_id`, `customFields`). Re-test on one record before relying on it, but do not plan a browser-automation workaround without checking first.

- **`PATCH /v3/users`: `email` cannot be changed, even from null** - the error is `email is not allowed to be changed`, and one rejected field fails the WHOLE patch. Send email on create only. Names, `allow_sms`, custom fields patch fine. `active: 0` is accepted and ignored.

- **`PATCH /v3/users` returns 500 for a handful of specific records** - in a bulk consent backfill a few records failed every time (the same ones on every retry, no error body). Nothing distinguishes them in the API; fix those by hand in the UI and keep a per-row failure report so a bulk write can be re-run idempotently.

- **`++972` phone corruption** - An n8n "Create User" node templated the phone as `"+{{ contact.phone }}"`, which prepended `+` onto an already-`+972...` stored value, producing `++972...` for dozens of records and single-`+`-prefixed records for hundreds more. Fix: normalize phones to digits-only `972XXXXXXXXX` (no `+`, no leading zero) before any write. `.replace('+', '')` patched the source; the existing dirty records in Arbox had to be cleaned manually (no API path). Lesson: never pass `+`-prefixed phone values through template strings that add their own `+`.

- **Pagination via `next_page_url`, filter `status === "active"`** - Both `GET /v3/reports/classesSummaryReport` and `GET /v3/schedule` paginate via `extra.pagination.next_page_url`. Fetch pages in a loop until `next_page_url` is null/absent. Always filter `status === "active"` to exclude cancellations and no-shows from session counts and schedule lookups.

- **`/v3/schedule` is GET; `registration_details` must be integer `1`; registrants are under `registration_Details` (capital D)** - Older flows POSTed to `/v3/schedule` and got `405 Method Not Allowed` (supported: GET/HEAD/PATCH). It is a **GET** with `location_id` + `from_date` + `to_date` (both dates required) as query params. `registration_details` must be the integer **`1`**, the string `"true"` returns `400 "registration details must be a boolean"`. Registrants come back under the key **`registration_Details`** (capital D), each with `full_name`, `phone`, `user_role` (filter out `staffMember`), `checked_in`. The window is capped at ~7 days; for a longer horizon, re-check on a rolling window rather than widening the range.

- **Schedule writes are coach and service only (spec read, not live-tested)** - `PATCH /v3/schedule` takes `schedule_id` plus `staff_member_id`, `second_staff_member_id`, `box_category_id`. No date or time field and no create-session endpoint, so moving a session in time is UI-only. `POST /v3/schedule/cancel` (`send_notifications`, `cancel_reason_id`) and `POST /v3/schedule/revive` exist.

- **`activeMembershipsReport` is a LIVE snapshot, not a time machine** - Passing a past `fromDate`/`toDate` does not reconstruct that date; memberships cancelled since then have vanished from the report. Historical paying-member counts must be rebuilt from multiple sources: current rows covering the date, plus `canceledMembershipsReport` rows covering it, plus renewal rows proven by that month's successful RECURRING charges in `transactionsReport`.

- **Future-start memberships and punch cards are invisible in `activeMembershipsReport`** - A plan bought today that starts next week is not in the active report until its start date, and session packs never appear there at all. Both show up only in `salesReport` (`status: "future"` or `start_date` after today). `salesReport` rows for plans are purchases (new signups, plan changes), not the monthly recurring charges, so it is the right source for conversions and pack growth. `classesSummaryReport` also 400s on a two-month range; query month by month.

- **manage.arboxapp.com profile-URL ids are a different id space than public-API `user_id`** - `/v3/users/{id}` exists and works for report user_ids (a 9-10M range), but UI profile ids (a much smaller number) 404 and appear in NO field of any public report or the full `/v3/users` list. There is no API path from a profile URL to a user; ask for name/phone instead.

- **An invalid report name errors back the complete list of valid report names** - `GET /v3/reports/xx` returns a 400 whose message enumerates every `reportName` the account accepts, the fastest way to discover endpoints like `inactiveMembersReport`, `salesReport`, `renewalsReport`. Also: `transactionsReport` used to return 0 rows silently for over-wide date ranges (it now hard-rejects them, see below), so query month by month.

- **Cloudflare in front of the API bans the default Python `urllib` user-agent** - Same key, same URL: urllib got `403 Forbidden` (Cloudflare `error 1010`), while curl, node and axios (and urllib with `User-Agent: curl/8.4.0`) pass. Send a real UA from scripts.

- **Rate limit is real** - a third report call within a couple of seconds returned 429. Serialize report calls, keep the client's 429 backoff.

- **Window limits differ per endpoint** - Lead reports (`allLeadsReport`, `leadsInProcessReport`, `convertedLeadReport`, `lostLeadsReport`, `trialClassesReport`) cap at 31 days; `GET /v3/tasks` caps at 7 days; `leadsInProcessReport` ignores the date window entirely and returns a live snapshot.

- **`salesReport` fields, and `Renew / Recurring Sales` rows are not new closes** - `reports/salesReport` (`fromDate`/`toDate` inside one calendar month, limit 500, paginated via `extra.pagination.next_page_url`) carries `sale_person_name`, `item_type` (plan / session / item / service / trial), `action` + `sub_action` and price/paid/debt. `Renew / Recurring Sales` rows are the automatic monthly charges credited to the original seller, not new closes; for commission on new sales keep only `action` in (New purchase, Purchase, Lead converted purchase).

- **`salesReport` filters on the membership START date and rejects ranges over 31 days with a 400** - A day pass bought today that starts next week is invisible to a yesterday..today window; poll yesterday..+28 days. (`activeMembershipsReport` accepts wider ranges.)

- **`transactionsReport` SUCCESS rows split by `item_name` reproduce the P&L lines** - membership plan names are membership revenue, everything else (session packs, intro offers, trials, one-off experiences, retail items) is packs and products. Verified on one month's P&L sheet to the shekel.

- **`transactionsReport` now hard-rejects ranges over 31 days** - `400 'The date range should not exceed 31 days.'` (it used to return 0 rows silently). Page with `page`/`limit=500` and follow `next_page_url`.

- **Declined card charges are `transactionsReport` rows with `status: FAIL`** - each carries a `transaction_payment_response_code` (commonest 004, 002, 133, 058). Retries log one FAIL row each, so one bad card can show 70+ rows; an unrecovered decline = last FAIL per user+item with no later SUCCESS.

- **`debtReport` is a live snapshot keyed on today** - `fromDate=toDate=<today>` returns current open debt (`debt`, `item_name`, `status`, `created_at`); a wide historical range returns 0 rows.

- **`canceledMembershipsReport` now requires `fromDate` + `toDate`** - it used to return every cancellation with no params. Without them: `400 INVALID FORM REQUEST 'from date' is required`; over 31 days: `400 'The date range should not exceed 31 days.'`. The range filters on `cancelled_time`, not `end_date`, so a point-in-time reconstruction has to walk 31-day windows back far enough to cover the notice period.

- **`membersOnHoldReport` takes a 31-day range at most and filters on the hold END date** - not the start date. To find holds that started in a window, also query the windows after it and filter on the start date locally.

- **Usage per member = `/v3/reports/bookingsReport`** - takes `fromDate`/`toDate` and returns one row per booking with user_id, full_name, membership_type_name, user_role (client/staffMember/lead) and `check_in` Yes/No. Count client rows with check_in=Yes. `entranceReport` returned 0 rows on our account; `activeMembersReport` has no membership field. Full report list is the `ReportName` enum in `arboxserver.arboxapp.com/docs/api.json`.

- **A late-September 2026 API v3 release changed a response shape without notice** - `GET /v3/reports/classesSummaryReport` `staff_member` went from a name string to an object `{user_id, full_name, phone, custom_field_value}`, a new `second_staff_member` appeared, and `staff_member_phone` disappeared. The release notes (academy.arbox.co.il new-releases) listed only *added* fields. Code calling `.trim()` on it crashed. Accept both shapes at the client boundary; when an Arbox task breaks, probe the live response and read the new-releases page before debugging logic.

- **Lead management is a full write API, unlike member records** - `POST /v3/leads` (required `first_name`, `phone`, `location_id`; optional email, gender, `source_id`, `status_id`, `campaign`, `assignee_id`, comment, `customFields`), plus `POST /v3/leads/updateStatus`, `/v3/leads/markAsLost`, `/v3/leads/createNote`, `POST /v3/tasks` and `POST /v3/schedule/booking/trial`. Lookups: `GET /v3/leads`, `/v3/leads/converted`, `/v3/leads/lost`, `/v3/statuses`, `/v3/sources`, `/v3/lostReasons`, `/v3/customFields`, `/v3/users/searchUser?type=phone|email`. Spec: `https://arboxserver.arboxapp.com/docs/api.json`. Leads and clients are the SAME user record (`user_role` lead / client / staffMember), so the id survives conversion and `searchUser` finds both.

- **No CSV lead import and no consent field; lead events only through Zapier or Make** - Lead events (New Lead, Update Lead Status, Lost Lead, Lead Converted, Trial Class) exist only through the Zapier app or Make, both paid; the native webhooks (below) carry no lead events, so otherwise poll. There is no documented bulk lead import, so a migration is a `POST /v3/leads` loop. Consent is only `allow_sms` / `allow_email` (yes / no / unknown), with no WhatsApp flag, timestamp, source or change history: anything auditable needs custom fields plus a log outside Arbox. Custom fields are writable by API but can only be CREATED in the UI (`GET /v3/customFields` returns `[]` until then).

- **`POST /v3/leads` does NOT dedupe (lead API, verified by live writes)** - a second create with a known phone returns 200 and makes a SECOND person with `phone: null` (Arbox silently drops the duplicate phone). Required `first_name`, `phone`, `location_id`; accepts `status_id`, `source_id`, `campaign`, `comment`, `customFields`. Always `searchUser` first; a create response with `phone: null` means you just made a duplicate.

- **`searchUser?type=phone` is format-agnostic for Israeli numbers** - 05X, 972, +972, dashed and national-only all match the same stored person, but a FOREIGN number only matches in full international digits (with or without `+`), never as a suffix. The search result carries `user_role` (`lead` vs member), `status_name` (shows `Lost` for a lost lead), `lead_source`, `campaign`.

- **`searchUser` has no name search** - `type` must be one of `email, phone, user_id, personal_id, rf_id`; anything else 400s with that list. It finds staff too (`user_role` staffMember), so a miss across phone, email and ID number means the person is genuinely absent (unless entered with other contact details).

- **Leads cannot be deleted by API** - `DELETE /v3/users/{type}/{userId}` returns 500 for every `type` tried (lead, leads, user, member, customer, id), with or without `location_id`. Test leads must be deleted in the UI; use a reserved-for-fiction phone (+1-202-555-01xx) and `allow_sms/allow_email: no` so no real person is messaged.

- **Lost and re-open** - `markAsLost` works; a later `updateStatus` reopens the lead (status goes from `Lost` to the new stage) but `lost_reason_name` stays on the record.

- **Custom fields** - write as `customFields: [{"custom-field-<id>": "value"}]` on create or PATCH; they read back as top-level `custom-field-<id>` keys on `GET /v3/users/{id}`. A select takes the option NAME. `Required: Yes` does not block API creates, but fields are attached to the public lead form and the member signup flow, so a required internal field gets shown to customers: keep internal fields non-required.

- **Settings are UI-only** - `/v3/statuses`, `/v3/sources`, `/v3/lostReasons`, `/v3/customFields` are GET only. Renaming a status or source keeps its API id; replaced sources stay in the list as `active: 0`.

- **A lead is a lead only until the first purchase** - ANY purchase converts it to a member, so a lead pipeline can only hold pre-purchase stages; post-purchase automations must key on what was bought, not on a lead status.

- **Lead owner is only in the reports** - `leadsInProcessReport` (`lead_owner` string + `lead_owner_id`, live snapshot per location) and `/v3/leads/converted?from_date&to_date` (`lead_owner` object `{first_name,last_name,user_id}`). Not on `/v3/users/{id}` or `searchUser`.

- **`GET /v3/leads?location_id&page&limit=500` returns OPEN leads only** - lost leads are excluded; `GET /v3/users` (same paging, `extra.pagination.next_page_url` null at the end) dumps everyone with `user_role` client / lead / staffMember. Together they are the fastest way to build audience CSVs.

- **Webhooks exist (Settings > Webhooks)** - bare URL, no auth header, events `purchase`, `trial_class`, `book_session`, `cancel_session`, `cancelled_class`, `cancelled_membership`, `membership_hold`, `entrance`, `sign_form`, task events and more. No lead events. Retry policy still unverified; payload shapes are in the next scar.

- **Webhook payload shapes (no event name in the body; recognise by fields)** - purchase = `purchase_type` ('Purchase' / 'Lead converted purchase'), `membership_user_id`, `membership_types_id`, `membership_type`, `membership_type_type` ('plan' / 'item'), `price`, `start`, `end`, `users_id`, `name`, `phone`, `email`, `sale_person_name`; cancelled_membership = `cancellation_time`, `new_end_date`, `membership_user_id`, `users_id`, `first_name`; membership_hold = `suspend_reason`, `total_days`, `start_date`, `end_date`, `users_id`. `membership_user_id` is also on every salesReport row: the natural idempotency key across webhook and poll. The first delivery arrived about 14 hours after saving the webhook (a quiet evening), so silence in the first hour is not a broken webhook.

- **A self-service purchase names the buyer as the seller** - On the `purchase` webhook, `sale_person_name` is the buyer's own full name when the member bought on the website or in the app (a day pass on a public join page, for example) and the staff member's name on a desk sale. Comparing the two, normalized, flags an online purchase; a follow-up task for the sales team can be opened on each new one.

- **`/v3/users/memberships?user_id=` lists every membership incl. items** - each row has `type` ('plan' / 'item'), `active` and `cancelled`: the reliable way to tell a first membership from a renewal / plan change.

- **Ending a membership by API works** - `POST /v3/users/memberships/cancel` with `membership_user_id`, `cancellation_date` (YYYY-MM-DD) and `cancel_reason_id` (ids from `GET /v3/membershipCancelReasons`), optional `comment`. Response `{active: 1, cancelled: 1, end: <cancellation_date>}`. Get the id from `GET /v3/users/memberships?user_id=`.

- **Tasks carry no creator** - `GET /v3/tasks` (7-day window, `from_date`/`to_date` required) returns assignee and description but never who created the task, and the webhook catalogue's `new_task` event is the only way to learn it. Bursts of identical unassigned tasks in one minute are a staff bulk action on the leads list, not an automation.

- **Task and lead housekeeping endpoints (verified live)** - `POST /v3/tasks/markAsCompleted/{task_id}` closes a task (no body; the task then reads `done: 1`, `done_by`, `done_time`). `POST /v3/leads/markAsLost` takes `{user_id, lost_reason_id, comment}` (ids from `GET /v3/lostReasons`). `GET /v3/users/{userId}` answers 404 once a user was deleted, so a 404 there means "already gone", not a bad id.

- **Finance API exists and is read-mostly** - `GET /v3/finance/reports/{invoices,receipts,cashFlow,sales}?from_date&to_date&location_id` (31-day max) lists every document with type (2 = tax invoice receipt, חשבונית מס קבלה; 3 = receipt, קבלה; 4 = credit invoice, חשבונית זיכוי), public PDF link, card voucher (`check_number`) and last 4 digits. `POST /v3/finance/documents` creates documents but every amount must be positive, so a negative receipt (refund by bank transfer) can only be issued in the UI.

- **A card cancellation in Arbox can produce documents without the processor refunding** - one charge was cancelled 20 minutes later (credit invoice + negative receipt on the same card voucher) and re-charged as 2 installments; the card company still settled the original charge. A credit receipt is not proof the money moved, check the customer's statement before closing a refund thread.

- **Debts on service memberships cannot be cleared by API (verified live)** - `POST /v3/users/memberships/update` with `{membership_user_id, debt: 0}` on a `service` membership returns `400 'membership type not allowed to cancel'` and changes nothing. `POST /v3/finance/documents` has no membership link, so a document cannot settle a debt either: write-offs are UI-only (profile > Memberships & Payments > appointment row pencil > Debt 0 + Note > Save; no document is issued). Debts read from `debtReport` (live) or `GET /v3/users/memberships` (`debt` per row); rows created for a future date (`active: 2`) carry a debt but stay out of `debtReport`.

- **A new class type outside a category group is closed to group-limited plans (verified live)** - Plans can limit by group (`CATEGORY_FREQUENCY` on a category group) or list classes by name (`CLASS_FREQUENCY`). A new box category with no `box_category_group` is then unbookable for those members; staff see "the membership is restricted ... register anyway?". Read it with `GET /v3/membershipTypes?with_membership_types_props=1` (`limitations`) and `GET /v3/schedule/boxCategories` (`box_category_group`); the fix is UI only (Settings: put the class in the group, add it to each plan's class list).

- **The API is metered** - Monthly call packages (5K, 10K, 25K, 50K, 100K); when the quota runs out the calls stop until the next month or an upgrade. Budget every poller: a handful of crons (polls every 30 minutes to every few hours) added up to about 86K calls a month and had to be cut to about 15K to 20K.

- **From December 2026 a call above 110% of the monthly quota is blocked until the overage is paid** - Only `GET /v3/users/searchUser` stays open; every other task that calls the API fails until then. Usage lives only in the UI report `https://manage.arboxapp.com/reports-v5/api-usage-report` (calls per month, calls per endpoint, requests left this month): the public API has no usage endpoint (all 68 documented paths checked). At a quota of about 20K a month, months of 30K+ calls would have been blocked, and one endpoint (`/v3/schedule`) was over half of all calls. Read the report before any bulk run (backfill, crawl, re-run).

## Conclusions / best practices

- Normalize all phone numbers to digits-only `972XXXXXXXXX` before writing to Arbox or any downstream platform. Never embed `+`-prefixed values in template strings.
- Do not assume member records are read-only any more: `PATCH /v3/users` works (names, `allow_sms`, `allow_email`, custom fields; never `email`) and leads are fully writable. Re-test on one record before planning a manual or browser-automation workaround; settings and deletes stay UI-only.
- Always paginate `classesSummaryReport` and `schedule` endpoints via `next_page_url`, and filter `status === "active"` to get clean session data.
- Query reports in windows of at most 31 days, serialize report calls, send a real User-Agent, and read the usage report before any bulk run: the API is metered and over-quota calls are blocked.
