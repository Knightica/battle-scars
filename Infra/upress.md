# uPress

**Use for:** Israeli managed WordPress hosting. We only meet it on sites inherited from other developers; the usual migration target is Cloudways.
**Status:** Legacy (inherited)

**TL;DR:** A "shared package" from another developer's account gives you the panel but no SSH and no ownership. "Transfer site between subscriptions" is a physical migration, not an ownership change. The domain usually sits behind a uPress-owned Cloudflare zone and the origin has no certificate for your domain, so never drop the Cloudflare proxy or switch nameservers before a real cert exists on the origin. Leaving is a two-step DNS move: A records in the uPress panel first (instant, proxy stays on), nameservers at the registrar later, old zone kept alive 48 hours.

## Setup & access

- Panel: `my.upress.co.il`. Support is by tickets from the panel (Sun to Thu, 9:00-17:00).
- Per-site tabs: Overview, WordPress, Performance, Security, Firewall, Backups, Emails, Development (FTP accounts, database, file manager, logs), Settings (DNS zone editor, redirects, domain alias).
- Hosts sit on VPS servers named `s-vps-il-<n>.upress.io`; temp domains look like `*.s<n>.upress.link`.

## Scars & gotchas

- **No SSH in the panel for a shared package** - The Development tab offers FTP accounts, a file manager, DB tools and logs, but no SSH. It has to be requested from uPress, and on a developer's multi-client VPS they are unlikely to grant it. The migration went ahead without it; the full-backup download was enough.

- **"Transfer site between subscriptions" (העברת אתר בין מנויים) is a migration, not an ownership transfer** - A previous developer used it to "transfer" the site. It moves the site to another subscription/server: 1-4 business days, 1-4h downtime, and DNS must be repointed if the domain is not on uPress NS. It also breaks server-licensed plugins. If the site lives on the developer's VPS with other clients' sites (the one we inherited shared a server with more than two dozen other live sites), there is no clean ownership handover: plan a migration instead.

- **The origin has no certificate for your domain when Cloudflare fronts it** - Panel shows "SSL certificate installed" and "the domain passes through Cloudflare", but the origin serves only `CN=s-vps-il-<n>.upress.io`. Direct HTTPS to the origin fails certificate validation. Switching nameservers away from the uPress Cloudflare zone (or turning the proxy off) takes the site down until a Let's Encrypt cert is issued on the origin. The Cloudflare zone belongs to uPress, edited in the panel's DNS editor, with no Cloudflare login.

- **Mail on `inbox.co.il` rides uPress's network** - MX `mx1`/`mx2.inbox.co.il` resolved to an IP whose netname is `UPRESS-SEC-L1`, separate from the site's "0 email accounts". Confirm mailboxes before cancelling a uPress plan.

- **Full backup is emailed as a 7-day link, 2GB cap** - Backups tab, "download full backup": a ZIP of files + `databases/<db>.sql`, link sent by email (Nextcloud share at `cloud.upress.io/s/<token>`). Plan cap 2GB. The dump starts with the MariaDB 10.6 sandbox line `/*M!999999\- enable the sandbox mode */`: strip line 1 before importing into an older client. Table prefixes are randomized (random letters plus an underscore). The cutover backup fit under the cap. Note the last order id in the dump before you switch: everything after it exists only on the new host, and rollback stops being clean from that minute.

- **uPress page cache drop-in** - `wp-content/advanced-cache.php` is uPress's. Remove it (and `WP_CACHE`) when restoring elsewhere.

- **Leaving uPress: A records in the uPress Cloudflare zone first, nameservers second** - The panel's DNS editor edits a Cloudflare zone owned by uPress, proxy on, SSL mode Full. Changing the A records for `@` and `www` there to the new origin switches traffic in about two minutes (checked with a marker file on the new origin) with no downtime and the Cloudflare proxy still in front; "Coming soon" mode was not needed and the store stayed open. The nameserver change at the registrar then only removes the proxy, and it can wait until the new origin has its own cert. Also purge the Cloudflare cache from the panel (the Hebrew "ניקוי מטמון CDN" button) whenever you remove files from the new origin, or the proxy keeps serving them.

- **Keep the uPress zone and site alive for 48 hours after the nameserver switch** - The parent NS TTL for `.co.il` is 86400 seconds, so resolvers may keep asking uPress's Cloudflare zone for a day after the registry publishes the new delegation. Both routes must answer the same origin. Rule we used: nothing in the uPress panel is touched until 48 hours after the registry publication. What to do with the prepaid plan after that (cancel or let it lapse) is the client's call.

- **Order for moving a .co.il domain off uPress** - (1) Build the new zone (DNS Made Easy on Cloudways) with every record the uPress zone serves plus the new mail records, verified against `ns10.digicertdns.com`. (2) Change A `@` and A `www` in the uPress panel's DNS editor to the new origin; live within two minutes. Add the new SPF, DKIM, DMARC and tracking records there too, because this zone keeps answering for a day or more. (3) Install the Let's Encrypt cert on the new origin while the uPress Cloudflare proxy is still in front (HTTP-01 passes through). (4) Change nameservers at the registrar. With some registrars (DomainTheNet), the request is not applied until the registrant confirms an email, within 3 days; the registrant may be someone other than the client (a relative of the owner, or the previous developer), so find out who before the evening of the cutover. (5) The .il registry publishes nameserver changes at its next zone publication, hours later (the next morning in our case). Public resolvers answered the new origin directly 30 minutes later. The DME domain in Cloudways flips to Active on its own at that point. (6) Leave the uPress zone and site untouched for 48 hours after publication. Only then retire the plan. What never happened: a cutover window, a maintenance page, a lost order. Real orders were paid on the new origin the same evening.

## Conclusions / best practices

- Treat an inherited uPress site as a migration project from day one: take a full backup, restore to Cloudways behind password protection, check server-licensed plugins, then cut over by flipping A records in the uPress DNS editor while the Cloudflare proxy is still on. Move nameservers only after the origin has its own cert, and keep the old zone 48 hours.
- Verify shared-server claims before repeating them to a client: a reverse-IP list over-counts (www duplicates, stale entries); request each domain against the origin IP with `curl --resolve` and count only real responses.
- A password-protected staging copy cannot prove a payment gateway (see Payments/gobit.md): test on the real hostname after the A records move.
