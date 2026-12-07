# Etsy (Open API v3)

**Use for:** Pulling a shop's orders (receipts), listings and shipments into our own systems. Marketplace side of a multi-channel setup.
**Status:** Active

## Setup & access

- Create the app at `https://www.etsy.com/developers/your-apps`. You get a **keystring** and a **shared secret**; keep both in a secrets store.
- New apps start **Provisional**: full API, but only accounts that own the app can authorize it. Request "full access" from Etsy once the integration works.
- OAuth 2.0 with PKCE, no client secret in the token exchange. Scopes for orders: `transactions_r shops_r` (`transactions_w` to write tracking back). Access token lasts 1 hour, refresh token 90 days and **rotates on every refresh**: persist the new one every time or you lock yourself out.
- Consent needs a registered callback URL. `http://localhost:<port>/callback` is accepted (the UI text says "host must be a domain name", localhost still passes). Add it under the app's **Callback URLs** before the first consent, otherwise Etsy shows "The requested redirect URL is not permitted".
- Shop id: `GET /v3/application/users/me` returns `shop_id` for the authorized user. Public fallback without OAuth: `GET /v3/application/shops?shop_name=<name>` (searches by prefix, returns many shops; match on `shop_name`).

## Scars & gotchas

- **Read-only audits need no OAuth** - `GET /v3/application/listings/batch?listing_ids=<up to 100>` (prices) and `GET /v3/application/shops/{shop_id}` (`review_average`, `review_count`, `transaction_sold_count`) plus `/shops/{id}/reviews` take only `x-api-key: keystring:shared_secret`. Use them for price checks and social-proof numbers so an audit never spends, and never rotates, the stored refresh token.

- **`x-api-key` must be `keystring:shared_secret`** - A bare keystring gets HTTP 403 `{"error":"Shared secret is required in x-api-key header."}` on every endpoint, including public ones. The OAuth token endpoint still takes the bare keystring as `client_id`.

- **Receipt `status` values are capitalized (`Paid`, `Completed`, `Canceled`)** - Not the lowercase values some docs show. Compare case-insensitively.

- **`was_paid=true` still returns canceled receipts** - They carry `status: Canceled`. Filter them out yourself.

- **`buyer_email` is `null` until Etsy grants the app email access separately** - Plan on no customer email.

- **`getShopReceipts` pages with `limit`/`offset` (max 100)** - Use `min_created` + `sort_on=created&sort_order=asc` as a cursor.

- **No API keys yet? Your own shop's reviews can still be read from its public shop page in a real browser** - On `etsy.com/shop/<shop>`, sorted by most recent, the reviews sit in `#reviews` as `li[data-region=review]` (`data-review-region` = review id). The page links carry `data-page` and load the next page in place (AJAX, the URL does not change), so click and wait until the first review id changes. Go at a human pace and stop on any CAPTCHA text. Each review shows its listing's main photo as a 170x135 crop (`il_170x135.` in the URL); `il_570xN.` in its place gives the whole photo, good enough to match listings to store products by image hash. A shop's whole review history was read this way.

## Conclusions / best practices

- Store the rotating refresh token in the system of record you already have (for example a Shopify shop metafield, see Ecommerce/shopify.md), never in an env var.
- Keep the one-time consent as a tiny local script with a `localhost` callback; a hosted redirect is overkill for one shop.
- Make the import idempotent on `receipt_id` and respect `is_shipped`: receipts shipped from Etsy must not re-enter a shipping flow.
