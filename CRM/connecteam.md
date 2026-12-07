# Connecteam

**Use for:** Staff time clock, shifts and employee records through the REST API (pulling hours for payroll).
**Status:** Active

## Setup & access

- REST API at `https://api.connecteam.com`, header `X-API-KEY`.
- Users: `GET /users/v1/users`. Hours: `GET /time-clock/v1/time-clocks/{id}/time-activities` with a date range.

## Scars & gotchas

- **Only the account owner sees API keys, and API access needs the Expert plan** - An admin who is not the owner sees only "Integrations" in settings, with no API section. Get the key from the owner's user.

- **Rate limit answers "Too many requests"** on quick loops over users or date ranges; pace the calls.

- **Data starts when the account started being used** - Earlier months need another source (payslips) instead.

- **`time-activities` returns raw shifts, and breaks come as a separate list** - `GET /time-clock/v1/time-clocks/{id}/time-activities?startDate&endDate` returns raw shifts (start/end timestamps, `isAutoClockOut`) and, per user, a separate `manualBreaks` list: breaks are not attached to shifts, so subtract each break from the one shift it starts in (never from a neighbour it touches), and flag a break with no end instead of subtracting it. Totals change after the fact as the manager approves late clock-in corrections, so re-pull hours on payroll day. Zero-length shifts are accidental clock-ins; the manager deletes them.

- **Pay-rates PUT returns `HAS_LOCKED_DAYS` when `effectiveDate` falls before approved timesheets;** retry per user with a later date. Its GET needs `startDate`/`endDate` within 365 days.

- **Time-activities GET range is capped at 3 months** ("Date range cannot exceed 3 months"); split longer ranges.

- **Auto clock-out is not settable via the API** - It is a dashboard setting only.

- **Python urllib gets HTTP 403 (Cloudflare user-agent block); curl with the same key works** - Shell out to curl or send a curl-like User-Agent.

## Conclusions / best practices

- Pull hours on payroll day, after the manager has approved late corrections: totals drift afterwards.
- Subtract breaks per shift from the `manualBreaks` list, and split date ranges to 3 months or less.
- Call the API with curl (or a curl-like User-Agent) from scripts, and pace loops to stay under the rate limit.
