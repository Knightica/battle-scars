# Omnisend

**Use for:** Shopify email and SMS marketing: automations (cart, browse, welcome, back in stock, reviews) and campaigns.
**Status:** Active

## Setup & access

- API version `2026-03-15`: base `https://api.omnisend.com/api/`, headers `Authorization: Omnisend-API-Key <key>` and `Omnisend-Version: 2026-03-15`. One key per brand (one brand per store).
- Docs index for every endpoint: `https://api-docs.omnisend.com/llms.txt` (automations, campaigns, forms, segments, templates, analytics, events).

## Scars & gotchas

- **`POST /campaigns/{id}/send` on a draft with the default strategy sends immediately** - Creating a campaign leaves `sendingSettings.strategy: "immediate"`. To schedule: `PATCH /campaigns/{id}` with `{strategy: "scheduled", scheduledAt}`, GET it back and check the strategy and a future time, only then call send; status becomes `scheduled`. To move a scheduled one: `POST /campaigns/{id}/restoreToDraft` (camelCase path), patch, send again.

- **Ready-made HTML goes in through `POST /email-templates/import` (`name`, `html`) and needs `[[unsubscribe_link]]`** - Omnisend still adds its own plain-text fallback and footer links. The campaign then takes `content.email.templateID`; `replyToEmail` must be a verified address or creation fails with 400 `replyToEmail ... not verified`.

- **A booster (resend to non-openers) can hang off a draft parent** - `type: booster`, `boosterSettings: {campaignID, sendTo: "nonOpeners", delay: {amount: 24, unit: "h"}}` plus its own `content.email.subject`; it stays `draft` and schedules itself when the parent sends. One booster per parent.

- **`GET automations?view=summary&include=blocks` returns every flow with its trigger, settings and full block tree** (delays, `sendEmail` with subject and sender, SMS text, the discount settings). One call per brand gives a complete read-only audit of what is live.

- **`analytics/reports` needs `dateRange.interval: "custom"` with RFC3339 `from` and `to`, plus a `timestamp` dimension** - Date-only strings or a missing interval return a bare 400 "invalid request body"; `from`/`to` without `interval: "custom"` is rejected. Metric `sent` works (monthly totals with granularity `month`); the `channel` dimension is unsupported for `sent`. Limits: 10 requests a minute and 55 a day per brand, so build queries carefully.

- **`brands/current` has no plan field** - Check the plan in the dashboard.

- **`settings.sendingThresholds.email: "nonSubscribed"` means the flow also emails people who never subscribed** - It is the default on the cart and browse abandonment templates. For an Israeli store that is a spam-law risk (marketing needs prior consent and a subject starting with "פרסומת", Hebrew for "advertisement"); check it in every audit.

- **What Omnisend sells is visible in Shopify too** - ShopifyQL `FROM sales SHOW net_sales, orders GROUP BY referring_channel` has an `omnisend` row (see `Ecommerce/shopify.md`). Handy when the analytics API refuses a query.
