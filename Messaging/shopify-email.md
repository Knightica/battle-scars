# Shopify Email (Shopify Messaging app)

**Use for:** Email campaigns to a Shopify store's own subscribed customers, from inside the store admin (app "Messaging", formerly Shopify Email).
**Status:** Active

## Setup & access

- No public API for campaigns: everything is done in the admin at `admin.shopify.com/store/<store>/apps/shopify-messaging`. Drafts have stable editor URLs (`.../editor/<id>`, review at `.../review/<id>`), handy for coming back to them.
- Sends only to customers with email marketing status `SUBSCRIBED`; targeting is by customer segment.
- Sender: the store's sender email (Settings > Notifications). It needs domain authentication, see the scars.

## Scars & gotchas

- **`{{ unsubscribe_link }}` renders a whole `<a>` tag, not a URL. Never put it inside `href="..."`** - A first email went out to a few thousand people with `<a href="{{ unsubscribe_link }}">`: the footer showed `" style=...">Unsubscribe` as text and the in-body link was broken (Gmail's own Unsubscribe button still worked through the header). Put the tag on its own, style it with a class in `<style>` (`.unsub a { color: ... }`), and in a Hebrew email put a Hebrew "to unsubscribe from the list:" label before it. Before any send, open the Review page and drag the scrollbar to the footer (wheel and End keys do not scroll that page under automation).

- **"Code your own" mangles typed HTML: paste it** - The code editor auto-closes tags as you type, so typing `<p>x</p>` through browser automation produces extra closing tags. Put the file on the macOS clipboard (`pbcopy < email.html`), click into the editor, cmd+A, cmd+V: a 16 KB template went in clean. The template must contain `{{ unsubscribe_link }}` and `{{ open_tracking_block }}`.

- **The app runs in a locked cross-origin iframe** - Browser automation sees no DOM inside it (page-reading and find tools return only the admin shell, iframe `src` is blocked), so its file-upload button cannot be fed a file and page scripts cannot set the editor. Work by screenshot and coordinates, plus clipboard paste.

- **One segment per email** - Picking a second segment in the To field replaces the first. A buyers-first send in waves therefore needs one draft per segment (and per language).

- **Default UTMs are `utm_source=shopify_email`, `utm_medium=email`, `utm_campaign=<subject>_<id>`, appended to every link** - Change them per email under "..." > Edit UTM parameters (or store-wide in email settings) to match the client's UTM convention, so they agree with any UTMs already in your links.

- **Domain authentication = 6 CNAMEs, and without it mail goes out from `store+<id>@shopifyemail.com`** - Settings > Notifications > Email domain authentication lists them: `mailerXXX`, `XXX._domainkey`, `XXX2._domainkey`, `mailerYYY`, `pdk1._domainkey.mailerYYY`, `pdk2._domainkey.mailerYYY`, each pointing at `*.email.myshopify.com`. An existing Google Workspace SPF/DKIM/DMARC setup does not cover it. After adding them, "I updated DNS records" moved the status to Propagating, then Authenticated within about 30 minutes (TTL 300). Check this before any campaign.

- **"Smart delivery" switches itself on for a large segment** and sends only to subscribers likely to engage (shown on the Review page). Fewer people get the email, but it protects the sender reputation on an old list.

- **Deliverability numbers lag** - Ten minutes after "Send now" the report still showed 0 sent and 0% bounce while sessions from the email were already counted. A bounce check between waves needs at least an hour.

- **Send now always confirms** ("You won't be able to undo this action"); Schedule is the other button on the Review page.

- **Free 10,000 emails a month, then $1 per 1,000, and the first send past the cap shows only the overflow** - For example, with two sends of 6,000 recipients, the first uses 6,000 of the free 10,000, the second is estimated at $2 (only the 2,000 beyond the cap), and every later one at $6. Price every remaining send at the full count, not from that first figure. The Schedule dialog shows the estimated cost before you confirm.
