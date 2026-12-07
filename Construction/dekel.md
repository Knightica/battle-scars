# Dekel price list (מחירון דקל)

**Use for:** Israel's standard construction and maintenance price lists: pricing contractor jobs, especially council work
**Status:** Research

**TL;DR:** Dekel is the price list Israeli councils and contractors work by. It has no public API, its terms forbid passing its prices to a third party, login is an SMS code to the subscriber's phone, and the only official export is an item list capped at 100 items. Do not build pricing on it: price from the contractor's own invoice history and let the contractor check Dekel by hand.

## Setup & access

- Cloud only (app.dekel.co.il, Dekel Mobile). Login is a one-time SMS code to the phone number the subscription is registered on. When that is someone else's phone, every login needs the code forwarded. No password or "remember this device" login seen yet (we asked Dekel).
- Subscriptions are per price list (construction and infrastructure; maintenance and renovation). The maintenance list has the same chapters plus 69 (building maintenance).
- Editions are monthly, and the previous month's edition can still be the current one well into the next month.

## Scars & gotchas

- **No public API** - The web app runs on an internal JSON API with a session cookie after the SMS code. Calling it from a server is fragile and not allowed.

- **The terms forbid passing prices on** - Terms section 2.7: the customer may not copy, print or pass parts of the price lists to any third party. Storing Dekel prices in a system needs Dekel's written OK; commit no Dekel prices to a repo.

- **The official export is an item list (bill of quantities) capped at 100 items** - To Excel (also SKN or PDF). Seven chapters were about 21,000 items, so a full export would be about 210 lists. Build lists from the items the contractor really bills, never whole chapters.

- **Search by code is exact; free text is weak** - Free text matches Dekel's exact wording only and sorts by code, so a line without a code needs a model to pick from about 50 results and a human to confirm.

- **A human-paced test was not blocked** - 12 searches, no Cloudflare, captcha, 403 or 429. That says nothing about the terms.

- **One job is many items** - Dekel splits a job into components: one installed unit splits into about six components (base, main element, tray, fitting, addition, fixture), each its own item. Mapping a field report to Dekel needs bundles per job type.

- **A Dekel price already includes materials, labour and profit, without VAT** - It says so in the chapter notes (codes ending .001). Never add the material on top.

- **Most of a contractor's billing is not Dekel** - Labour per worker-hour, branded fittings and the contractor's own items are not Dekel items. In one contractor's billing only large council jobs carried Dekel codes, at the Dekel price or under it (councils usually pay "Dekel minus X percent" per contract).

- **No change notices, small drift** - A subscriber sees a new price only when they look; checking about once a quarter and on known price rises is what we saw. Drift is small: one item moved about 0.5% over two monthly editions, another about 3% between an invoice and the edition two months later.

- **No real alternative for councils** - Most municipalities price by Dekel; competing lists exist but nobody uses them, so a contractor cannot switch away from it.

## Conclusions / best practices

- Price from the contractor's own invoice history (last price per item and payer). The contractor checks Dekel by hand when a change is suspected and corrects the draft; the system remembers the correction.
- If Dekel data must enter a system: Dekel's written approval first, then item lists built from the contractor's real items.
- Keep any SMS-code login human-paced: one attempt per run, never a retry loop.
