# Smoove (email marketing)

**Use for:** Newsletters, signup forms and welcome coupons for a WooCommerce store.
**Status:** Phased out (client-owned)

## Setup & access

- Smoove talks to WooCommerce through a REST API key (read_write, owned by an admin user). It polls orders, products, categories, settings and system status (every 5 hours by Smoove's own sync setting, plus a purchase trigger), user agent `Smoove BPM Engine`, from Azure IPs.
- WordPress side: the Smoove abandoned cart trigger plugin (owns the checkout consent box). A Smoove Elementor forms connector plugin also exists; remove it when the forms are not used.
- A Smoove user of your own (admin, export on, sending of mail, SMS and test mail off) beats using the client's login: no login code to chase from the client each session.
- Signup forms on the site are Smoove landing pages in iframes.

## Scars & gotchas

- **Welcome coupons come through the WooCommerce REST API** - one `POST /wp-json/wc/v3/coupons` per signup: an 8-character lowercase code, a percentage discount, expiry at midnight a set number of calendar days after the signup (so the real window is shorter than the setting), and no usage limit or email restriction unless the site adds them. Enforce the rules on the site: `woocommerce_new_coupon` for the usage limits, `woocommerce_rest_insert_shop_coupon_object` matched on the user agent for the expiry.

- **A coupon cannot be tied to the subscriber's email from Smoove** - Smoove support confirmed it, so a code that is forwarded works for anyone; single use (usage limit 1) is the protection.

- **Form field rules are not in WordPress** - which signup fields are required (a birthday field, for example) is set inside Smoove; nothing in Elementor or the site changes it.

- **Count Smoove welcome emails from the coupons it creates** - with no Smoove login, the 8-character lowercase codes Smoove posts through the REST API give a usable signup count (nearly all coupons created over a 90-day window were Smoove's). The other automations (a review request some weeks after an order, a birthday email) and the abandoned cart trigger's feed leave no trace in WordPress: none of their timing or text is visible there.

- **The REST API refuses scripts called from a workstation** - rest.smoove.io sits behind Cloudflare and answered a Python script with 403 "Error 1010: Access denied" (browser signature). The same GET from the WordPress server through `wp_remote_get`, the way Smoove's own plugin calls it, works, and the key never leaves the server. Header `apiKey: <key>` as the plugin sends it (the Swagger spec names `Authorization`). A small GET-only PHP export script run on the server (JSON to stdout) does the job.

- **What the API exports, and what it does not** - it gives active contacts (`/v1/Contacts`, pass `fields` and `includeCustomFields`/`includeLinkedLists`, null fields are left out of the JSON), unsubscribed ones with date and reason (`/v1/Contacts_Unsubscribers`; `/v1/Contacts_Blacklisted` returned the same set), every status including Deleted (`/v1/Contacts/status`; deleted contacts exist only there, as id, email and phone), list members with join time, form signups with IP and page (`/v1/LandingPages/{id}/Recipients`), and per email the statistics and every recipient's result (`/v1/Campaigns/{id}/Statistics` and `/Recipients`, 100 per page). It has no list of emails (`GET /v1/Campaigns` is 405), no HTML, no clicks per link, no automations and no SMS text. Take the email ids from the campaigns screen (a React app on ui.admin.smoove.io; the rows' data sits in React props). Recipient rows can be gone for old emails: an older newsletter showed sends in its statistics and zero recipient rows.

- **Active does not mean mailable** - on one store about 40 percent of the active contacts had `canReceiveEmails: false`, mostly buyers Smoove's WooCommerce sync added without consent. Count the consent flag, never the Active status, when sizing or migrating a list.

- **Both Smoove plugins report their removal to Smoove** - the Elementor connector's deactivation hook and the abandoned cart trigger's install/uninstall hooks call `maybe_inform_plugin_usage`, which posts the site name and the admin email to a Smoove list. Deactivate with WP-CLI `--skip-plugins=<slug>` so the plugin is not loaded and the hook does not run, then delete.

- **The abandoned cart trigger's "restore" setting is not a consent leak when the consent box is on** - with `smac_mailing_receipt_consent=yes` and a label, a cart of an unsubscribed or deleted contact goes to Smoove (with `restoreIfUnsubscribed=true`) only if the shopper ticked the consent box, which is a new opt-in. Without that option it falls back to the terms checkbox: check the option before changing the setting.

- **Turning the Smoove plugins off does not cut Smoove off** - its WooCommerce sync runs from Smoove's side through the REST key (orders every 5 hours), not through either plugin. With both plugins off, Smoove keeps pulling orders, adding the buyers as contacts and running its post-purchase automations (thank-you, review request). To stop it for real: pause each automation in Smoove and revoke the REST key (or make it read-only first); until then expect Smoove emails to buyers.

- **The automations list lives on admin.smoove.io** - `https://admin.smoove.io/modules/contacts/ContactReactWrapper.aspx?app=bpmnsList`; `app.smoove.io` answers 403 for it. Each automation opens in `BpmnEdit.aspx` (`iid=<id>`), where the עצירה (stop) and הפעלה (start) buttons pause and resume it without deleting anything.

- **Stopping an automation drops everyone inside it** - the עצירה (stop) confirmation says contacts in the flow stop where they are and do not continue when it is started again. A delayed step (say, a review request two weeks after purchase) loses its whole queue: when the replacement takes over, backfill from the store the purchases made in the delay window before the stop time. Revoke the WooCommerce REST key too: Smoove keeps reading through it every few minutes (the last access came minutes before the revoke).

## Conclusions / best practices

- Keep coupon rules (usage limits, validity) in WooCommerce, where we control them, not in Smoove.
- Ask the client for a Smoove user of our own early: form and automation changes all happen there.
- To leave Smoove, export through the API from the WordPress server first (contacts with consent flags, unsubscribes, statuses, lists, signups, every email's recipients), then rebuild form, consent, welcome code and sender in-house.
