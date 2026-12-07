# battle-scars

**Hard-won, platform-specific lessons from shipping real automations in production.**

Every file here is a scar. Something broke in a live system, we figured out why, and we wrote down the fix that held. Not the happy path. The landmines. The stuff the official docs don't warn you about until it has already cost you a weekend.

```
// the docs tell you how it's supposed to work.
// this repo tells you how it actually breaks.
```

## Who we are

We're **[Knightica](https://knightica.com)**, an AI automation agency. We help businesses run leaner and stay ahead of change with modern technology. In practice that means we wire a lot of third-party platforms together, payments, messaging, CRM, analytics, hosting, and every one of them has its own way of biting you.

This repo is what we learned, cleaned up and made public.

## Why we're sharing it

We believe in **simplicity** and **honest communication**, so keeping this locked in a private wiki felt wrong. Integration knowledge usually dies in Slack threads and postmortems. These lessons are reusable and carry nothing client-specific, so there's no reason not to publish them.

If one bullet in here saves you a production incident, it did its job. That's the whole point.

## How to read a file

Each file assumes you already know roughly how the platform works and just need the sharp edges. Pair it with the vendor's own docs the first time. Two things worth knowing:

- **These capture what breaks, not how to start.** A landmine map, not a tutorial.
- **Live platforms drift.** APIs, dashboards, and pricing change. Treat every scar as a snapshot of a live platform: re-verify against current docs before betting on it, and open an issue if it no longer holds.

Start with **[`PATTERNS.md`](PATTERNS.md)**, the platform-agnostic rules (idempotency, fail-closed payments, phone normalization, queue isolation, secret hygiene). They hold no matter what you're wiring. Then jump to the platform you're touching.

## Index

### Payments
| Platform | What bites |
|---|---|
| [PayPlus](Payments/payplus.md) | Unsigned IPN (approve only on the verified answer), dashboard-vs-per-request double-fire, iframe checkout, no-charge standing orders fire no IPN, sandbox keys 403 on prod, IP-allowlist 1010, foreign-card refund refusals |
| [Rivhit](Payments/rivhit.md) | Duplicate-invoice incident, misleading doc-type env var, credit notes for refunds, allocation number needs `id_number`, receipts are a separate module, `Document.List` ignores `document_type` and omits receipts |
| [Greeninvoice](Payments/greeninvoice.md) | VAT-on-top math, doc type 320, undocumented webhook HMAC, two events per payment, no webhook-management API, sequential-date rule, preview as validator, one receipt can close several invoices |
| [Hyp](Payments/hyp.md) | Return address must point at the plugin, same-day cancel vs refund, no test terminal before the signed agreement, classic checkout only, invoicing on by default, cp1255 return parameters |
| [Gobit (Tranzila)](Payments/gobit.md) | ionCube build pins the PHP version, license bound to the server, orders confirmed only by Tranzila's notify (no retry), in-app browsers fail silently, plugin updates lose notifies |
| [Pelecard](Payments/pelecard.md) | A device quote bundles a software-interface form that opens new terminals, the online form is a new-terminal form too, direct debit moves only when asked in writing |
| [Masav](Payments/masav.md) | 128-character fixed-width records, cp862 reversed Hebrew names, the totals line differs by bank, shekels to Israeli accounts only, pension fund accounts are per fund |
| [Bank Hapoalim](Payments/bank-hapoalim.md) | Masav cannot pay abroad, FX batch format unpublished, plain Latin beneficiary names, nature of transfer follows the goods, 4x35 remittance lines, direct-debit PDF names the user who set it up |
| [Bank Leumi](Payments/bank-leumi.md) | Account export has no payee accounts (HTML saved as .xls), the upload asks for the software type that decodes names, a Masav upload posts as two lines, the signature PDF is the confirmation |
| [Bank of Israel FX rates](Payments/bank-of-israel.md) | The current-rate endpoint ignores the date, no weekend or holiday rates (take the last one before), UNIT_MULT for currencies quoted per 10 or 100 units |
| [Isracard](Payments/isracard.md) | Payout month vs sale month gives false gaps, deposits match the register day by day, fee-invoice PDFs come out reversed, the files code is per merchant |
| [Beecomm (POS)](Payments/beecomm.md) | No API (Z reports and the daily email are the feed), credit accounts sit outside the Z, tips default to cash, package drinks show as discounts, daily emails skip days |
| [Sumit](Payments/sumit.md) | Export is an index with no amounts, download links are public, non-tax-invoice documents get returned, over-threshold invoices without an allocation number are removed |
| [Invoicing apps (emailed PDFs)](Payments/invoicing-apps.md) | Each app hides the PDF differently: short links, viewer pages, click-tracking redirects, JavaScript shells that need headless Chrome |

### Messaging
| Platform | What bites |
|---|---|
| [ManyChat](Messaging/manychat.md) | 1 req/sec limit + blast starvation, dup-subscriber recovery, `phone_lookup` you must stamp yourself, `sendFlow` 200 is not delivery, contact import gated, 250 messages a day until business verification, template link buttons count 0 clicks |
| [Telegram](Messaging/telegram.md) | Supergroup-only reactions, 24h getUpdates buffer, a bot never sees its own or other bots' messages, webhook and getUpdates are exclusive, sticky `allowed_updates`, chat id changes on supergroup conversion |
| [Green API (WhatsApp)](Messaging/green-api-whatsapp.md) | Phone chat-id format, silent group add/remove failures, Meta's account-level spam guard hits any unofficial bridge, `idMessage` is not delivery, 400 means a dead instance, history starts at link, 429 on parallel reads |
| [Shopify Email](Messaging/shopify-email.md) | `{{ unsubscribe_link }}` is a whole tag, typed HTML gets mangled (paste it), one segment per email, 6 CNAMEs or mail leaves from shopifyemail.com, $1 per 1,000 past the free 10,000 |
| [Omnisend](Messaging/omnisend.md) | `send` on a draft fires immediately, template import needs `[[unsubscribe_link]]`, analytics reports need a custom interval (55 a day), default flow thresholds can email non-subscribers |
| [Smoove](Messaging/smoove.md) | The REST key sync keeps running after the plugins are off, stopping an automation drops its queued contacts, Cloudflare blocks scripts, Active is not mailable |
| [InforU (SMS)](Messaging/inforu.md) | Basic-auth token needs allow-all IPs, OTP autofill needs a last line with origin and code, plain GSM-7 text, `GetQuota` as a credential ping |

### Marketing & analytics
| Platform | What bites |
|---|---|
| [Meta Ads](Marketing-Analytics/meta-ads.md) | Targeting full-replacement, Advantage+ edit locks, immutable ad-set fields, `end_time` must be epoch, `spend_cap` unit trap, dev-mode app cannot create creatives, Meta-set daily spending limit, partner BM access, MER vs ROAS |
| [GA4](Marketing-Analytics/ga4.md) | SA access via Admin API, custom channel group replaces (not extends) the default, key events pre-fire, MP drops malformed session_id behind a 2xx, bots fingerprint by screen size, a Shopify app double-sends events |
| [GTM](Marketing-Analytics/gtm.md) | No official MCP (use a per-client service account), stale workspace publish reverts newer changes, auto `dest_ga` tag breaks `create_version`, dlv keys leak between events, Clarity ignores Consent Mode, API 429 quota |
| [Google Ads](Marketing-Analytics/google-ads.md) | Developer token lives on the manager account, GA4 imports arrive HIDDEN, every category defaults to biddable, Maximize Conversions cold-start CPC blowup, UI keywords default to BROAD, v25 field removals, passkey lockout |
| [Microsoft Clarity](Marketing-Analytics/clarity.md) | Project ID check (tag URL 200 vs 204), the loader hides the full tag URL, EEA/UK/CH run cookieless without a consent signal, no Shopify checkout recording, masking draws digits as boxes |
| [Google Search Console](Marketing-Analytics/google-search-console.md) | The indexing report has no API (URL Inspection on a candidate list), Googlebot crawls POST-only fetch endpoints and raises 4xx alerts |
| [PixelYourSite](Marketing-Analytics/pixelyoursite.md) | A PHP session on every page view kills page caching, the GA module will not switch off, real settings live in its own table, a server request per event |
| [UTM policy](Marketing-Analytics/utm-policy.md) | A full tagging standard: source/medium vocabulary to GA4 channels, per-scenario recipes, deterministic build method, redirects strip tags |

### Automation
| Platform | What bites |
|---|---|
| [Trigger.dev](Automation/trigger-dev.md) | One project per codebase, syncEnvVars gaps (sourced .env, GitHub deploys skip it), free-plan cap freeze, `maxDuration` kills never retry, schemaTask drops bad input silently, a Deploy-only key cannot deploy, the MCP reads dev by default |
| [n8n](Automation/n8n.md) | Disconnected trigger returns 200 and drops every payload, Crypto node has no `require`, webhook-path secrets, retry from the failed node, SQLite edits need `workflow_history`, MCP edits can deactivate a live flow |

### CRM
| Platform | What bites |
|---|---|
| [Monday](CRM/monday.md) | Label id not text or position, per-field rate-limit surge, no dashboards or automations API, board moves need API-Version 2025-10 and an owner, deleting an item blanks connect columns, checkbox read/write asymmetry |
| [Calendly](CRM/calendly.md) | iCalUID + organizer dedup layers, cancellation handling, polling not webhooks |
| [Cal.com](CRM/cal-com.md) | Webhook-driven, wrapped payload, x-cal-signature-256 HMAC over raw body, embed metadata never forwarded (use hidden booking questions), notes not at `payload.notes`, preview-URL webhook goes dark silently, icon taps ignored |
| [Arbox](CRM/arbox.md) | Metered API blocked above 110% of quota, reports capped at 31 days, urllib user agent banned, leads never dedupe and cannot be deleted, email immutable on PATCH, live-snapshot reports, UI ids vs API ids |
| [Connecteam](CRM/connecteam.md) | Owner-only API keys on the Expert plan, breaks come as a separate `manualBreaks` list, 3-month range cap, locked days reject pay-rate changes |

### Infra
| Platform | What bites |
|---|---|
| [Supabase](Infra/supabase.md) | RLS recursion + deny-by-default, enable RLS explicitly, PostgREST silently caps reads at 1000 rows, upsert 409 without `on_conflict` (and no upsert onto a partial unique index), no auto-grants on new tables from 2026-10-30, Management API reads return secrets, MCP `get_logs` is dead |
| [Netlify](Infra/netlify.md) | MCP silent failures, build OOM, raw-body HMAC, secret env vars bind at build and cannot be read back, redirect rules never hide deployed files, the ignore rule can cancel deploys, Pro credit burn, domain and SSL quirks, `config.rateLimit` not enforced |
| [Cloudways](Infra/cloudways.md) | MX needs the raw REST API (MCP bypasses fail), new zones answer REFUSED for minutes, NS switch before the zone is filled, SSH ForceCommand (use Git Deploy), Varnish skips session cookies, git pull deletes files, no mail without the SMTP add-on |
| [Webflow](Infra/webflow.md) | Client-owned site goes dark with zero errors in your stack, unverified domain 404s every path, form webhook orphaned by host migrations, receipts only as HTML email |
| [Lovable](Infra/lovable.md) | Exports ship dead hostnames, invented date logic, weekday hardcoded in copy, a second unmanaged Supabase PII store with a public key in the bundle, uploads full of unreferenced duplicates |
| [GitHub](Infra/github.md) | Org-vs-personal placement, async transfers + stale remotes, deploy keys, CODEOWNERS + access-model traps, Free orgs have no branch protection, force-push does not purge orphaned commits, Git Data API server-side restore |
| [WordPress](Infra/wordpress.md) | Old-URL redirects must hook `wp` at priority 0 (attachments skip the 404), every mu-plugins root file loads, core auto-updates itself, placeholder salts in the database |
| [uPress](Infra/upress.md) | No SSH on shared packages, "site transfer" is a migration, the origin has no cert behind uPress Cloudflare, A records first and nameservers later, backup link capped |
| [cPanel / JetBackup](Infra/cpanel.md) | JetBackup 5 user API for scripted backup pulls, the cPanel port closed to datacenter IPs, snapshots are last night's data |
| [.il domains (ISOC-IL)](Infra/il-domains.md) | Transfer email goes to the registrant and silence approves, nameservers and validity do not move with the domain, whois.isoc.org.il is the clean source |
| [Junction](Infra/junction.md) | A Sandbox key answers 401 invalid token on the production host, production needs a paid plan and a DPA, create the new key before deleting the old one |
| [macOS](Infra/macos.md) | iCloud `rm` propagates to every device, Trash vs purgeable accounting, launchd TCC and open-files limits, openrsync handle leak with link-dest, Keychain 4 KB truncation, Word AppleScript -1708 |
| [Tailscale](Infra/tailscale.md) | Funnel over SSH hangs silently until enabled, symmetric NAT forces DERP, one Tailscale per Mac for every user, a tagged-key join waits on the network extension |
| [Syncthing](Infra/syncthing.md) | Ignored files block folder deletion on the peer, sync-conflict copies, `.git` syncs (run git on one side only), `.stignore` never syncs, CSRF 403 on basic auth |
| [LibreOffice](Infra/libreoffice.md) | Headless docx-to-PDF shows RTL parentheses unmirrored, spaced digit runs and cut-off margin comments: trust it for layout only |
| [Microsoft Word (.docx comments)](Infra/microsoft-word.md) | A comment lives in four XML parts plus three body anchors, keep the last paragraph's paraId, replies are separate comments, Hebrew comments need `w:bidi` |
| [Poppler](Infra/poppler.md) | Hebrew pdftotext is full of bidi marks, RTL punctuation lands on the wrong side, BSD sed rejects the mark range, crop flags are pixels at your `-r`, signed-copy diff recipe |
| [Video production](Infra/video-production.md) | The OBS camera ID encodes the USB port, hardware H.264 plus the screen recorder overloads one encode engine, Resolve 21.1 moved Python to Studio, ffmpeg seamless loop |

### Google
| Platform | What bites |
|---|---|
| [Google Workspace APIs](Google/workspace-apis.md) | DWD scopes must match exactly (one bad scope kills the token), SA-key org policy, calendar.events for deletes, draft ids die on send, Hebrew needs RFC 2047, deleting a user deletes every Drive file they own, AI agents move to Google's MCP servers from Feb 2027 |

### Ecommerce
| Platform | What bites |
|---|---|
| [Shopify](Ecommerce/shopify.md) | Dev Dashboard scope approval and `read_all_orders`, silent 20-theme cap, unquoted datetimes and `created_at` ignored in search, one currency only in Israel, storefront bot check 429s, ShopifyQL cost budget |
| [WooCommerce](Ecommerce/woocommerce.md) | IL VAT/currency config, WAF allows only `wc/v3`, read-only keys 401 on writes, deleting a user deletes its REST keys, coupon category exclusions, a pending order is no proof of no purchase, From is also Reply-To |
| [Elementor](Ecommerce/elementor.md) | Backgrounds rebuilt from the media id, the CLI cannot rewrite CSS files, popups need display conditions, `clear_cache` behind a page cache breaks styling, odd column sizes collapse |
| [CartFlows Cart Abandonment Recovery](Ecommerce/cartflows.md) | PHP-serialized fields, capture starts only once the email is valid, "exclude orders" means completed statuses, tables survive uninstall |
| [WPLoyalty](Ecommerce/wployalty.md) | The reward-earned email never fires on points-only programs, birthday and level emails need campaigns, `allow_earning_when_coupon` blocks only loyalty coupons |
| [ShortPixel](Ecommerce/shortpixel.md) | WebP exists only for images optimized while it was on, delivery is a separate switch, nginx hosts need picture-tag delivery |
| [Etsy](Ecommerce/etsy.md) | `x-api-key` needs keystring:shared_secret, the refresh token rotates on every refresh, capitalized receipt status, canceled receipts under `was_paid`, `buyer_email` is null |
| [Amazon Seller Central](Ecommerce/amazon-seller-central.md) | Business Reports needs its own permission, Vendor-style column names on a seller account, ENABLED campaigns past their end date, automated fetches blocked fast |
| [Comax](Ecommerce/comax.md) | SOAP 200 with an error row, undocumented date format, connectors only push web orders in, POS exports with title rows, duplicate customer cards |

### Logistics
| Platform | What bites |
|---|---|
| [Shipper Global](Logistics/shipper-global.md) | Israel Post demands a Hebrew city and street, local phones fail (+972 only), the pickup calendar needs a chosen rate first, API booking needs a default card, async `CARRIER_WAITING` |
| [LionWheel](Logistics/lionwheel.md) | The key travels in the query string (never log the URL), street and house number sent apart, `pickup_at` format unverified |

### Legal
| Platform | What bites |
|---|---|
| [Net HaMishpat + Israeli Legal Aid](Legal/net-hamishpat.md) | No public court API, smart-card-bound access, five-vendor court-sync market with a Legal Aid gap, statutory fee schedule, Israeli cloud/confidentiality position |
| [Israeli Companies Registrar (data.gov.il)](Legal/il-companies-registrar.md) | A company number that passes the check digit can still be the wrong company, look it up and compare with the stamp, gershayim stored as a tilde |

### Utilities
| Platform | What bites |
|---|---|
| [Israel Electric (IEC)](Utilities/israel-electric.md) | No requests by email (online form only), 450-character text limit, attachment size cap, quick-pay link with %26, company email bills need IEC's own form |

### Construction
| Platform | What bites |
|---|---|
| [Dekel price list](Construction/dekel.md) | No public API, SMS-code login, terms forbid passing prices on, export capped at 100 items, one job is many items |

### AI
| Platform | What bites |
|---|---|
| [Claude Code (agent tooling)](AI/claude-code.md) | Claude in Chrome silently dead in Arc, dedicated agent-browser pattern, no TTY for sudo, `claude -p` login expiry and locked SSH keychain, folder moves strand per-path state, self-updating hooks must replace by rename |
| [Claude API (Anthropic)](AI/claude-api.md) | Code-fenced JSON breaks JSON.parse, lone UTF-16 surrogates reject the request, DD/MM dates read as MM/DD, key expiry fixed at creation, unscoped keys need `anthropic-workspace-id` |
| [Hermes Agent (Nous Research)](AI/hermes-agent.md) | Always-on agent daemon: MCP tools ungated, no RBAC, container backends skip the approval gate, one poller per bot, marketplace image skips your SSH key, unofficial WhatsApp bridge, memory files hard-capped and never auto-compact |
| [Pocket](AI/pocket.md) | Non-sticky MCP sessions (404), no background sync, action items miss spoken Hebrew, the transcript lands before the summary webhook, re-delivery under new ids |
| [ElevenLabs](AI/elevenlabs.md) | A per-key credit cap returns quota_exceeded, curl `-F` breaks on `;` or `,` in paths, long synchronous calls take minutes, `words[]` carries timed `spacing` entries |
| [pyannoteAI](AI/pyannote.md) | `match` null even at score 90, extra voiceprint fields 400, acoustics decide the score, false matches on phone audio, the trial caps at 10 voiceprints |
| [whisper.cpp](AI/whisper-cpp.md) | `-oj` JSON holds raw control characters, Hebrew needs the tuned model, 16 kHz mono WAV input |
| [Granola](AI/granola.md) | Share links 403 to WebFetch, notes live in Next.js `__next_f` chunks, no transcript behind the chat link |

### Design
| Platform | What bites |
|---|---|
| [Miro](Design/miro.md) | Images cannot be moved into a frame after creation, image x/y is the center but SVG is top-left, read a board via the accessibility outline, wrong-account invites fail silently |
| [intl-tel-input](Design/intl-tel-input.md) | `separateDialCode` leaves `el.value` without the country code, `getNumber()` needs the utils bundle |

### Cross-cutting
| Doc | Why |
|---|---|
| [PATTERNS.md](PATTERNS.md) | Platform-agnostic scars: reliability and fail-closed checks, timeouts, secret hygiene, offboarding and account ownership, data hygiene, payments, scroll/canvas, rendering/print/RTL, headless browsers, monitoring, consent gating |
| [GLOSSARY.md](GLOSSARY.md) | Shorthand whose meaning here isn't the textbook one (MER, soft-skip, fail-closed, mirror column) |

## A note on scope

These are field notes, not a certification. The platforms here **skew toward the Israeli business ecosystem** (local payment providers and banks, invoicing, CRM, WhatsApp-first messaging, government portals, the courts), **but plenty are international** too: Shopify, GA4, GTM, Google Ads, Meta, Supabase, Netlify, Trigger.dev, Cal.com, Webflow, Lovable, Claude, Hermes Agent, macOS, Tailscale. Some lessons are therefore regional (VAT, Hebrew handling, local vendors) and some are specific to the stack we run. Take what applies, leave what doesn't.

Found a mistake, or have a scar of your own? Open an issue or a PR. We'd rather be corrected than confidently wrong.

## License

Published under [CC BY 4.0](LICENSE). Use it, quote it, build on it.

```
// built from real projects, sanitized of anything client-specific.
```

Made with scars by the Knightica team.

**Make the Right Move.**
