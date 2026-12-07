# PixelYourSite

**Use for:** Meta Pixel + Conversions API (and optionally GA) on WooCommerce.
**Status:** Active (inherited)

**TL;DR:** It ships browser and server events with matching event IDs, and it can also inject its own GA tag. Watch for sessions and extra tags that hurt caching and data.

## Setup & access

- WordPress plugin: Meta Pixel in the browser plus server-side Conversions API copies of each event, with matching event IDs, and an optional GA tag.

## Scars & gotchas

- **Starts a PHP session on every page view, which disables page caching** - `session_start()` sends `PHPSESSID` and `Cache-Control: no-store`, so Varnish cached nothing. Behind Varnish the session was useless anyway (cookies stripped on cacheable URLs). The `pys_skip_session` filter turns it off for guests; landing-page data falls back to its own cookies.

- **Turning its GA module off in the option does not stick** - `pys_ga.enabled` saved as false and the plugin still reported GA enabled and printed the tag (a measurement id from a different property). The `pys_pixel_disabled` filter, returning `['ga']` for slug `ga`, removes only the GA module; Meta keeps working.

- **Event IDs survive full-page caching** - With `ajaxForServerStaticEvent` on, the browser generates a fresh event ID per visitor for static events, so a cached page does not send one shared ID. Raw Meta Pixel stats show about 3 Purchase events per order (1 browser, 2 server); Ads Manager deduplicates.

- **PixelYourSite 11 keeps its real settings in its own table, `{prefix}pys_options`** - The `pys_facebook` row in wp_options is a leftover: it still named an old pixel (silent for months) while the plugin sent everything to a different one. Read settings through the plugin (`PixelYourSite\Facebook()->getOption( 'pixel_id' )`, `PYS()->getOption(...)`), and confirm in the page source and in the pixel's stats which pixel really fires.

- **Its external_id is the `pbid` cookie** - The value is used as is when it is already a 32 or 64 character hex string, otherwise SHA-256 of it lowercased. A logged-in user's `external_id` user meta wins. A replacement that keeps reading `pbid` keeps returning visitors' ids continuous.

- **Details a replacement has to copy to match its events** - ViewCategory is a custom event whose content_ids are the first 5 products in reverse order (it prepends). category_name lists every product category, parents first. A variable product's ViewContent uses `content_type: product_group` with the parent id. Values are strings. It calls `fbq('optinMetaEnabledCapi', pixelId)` (Meta-enabled Conversions API) right before `init`.

- **It loads the server with a request per event** - With "server events through AJAX" on, every PageView and ViewContent triggers an admin-ajax request so PHP can send the Conversions API copy (and it starts a PHP session). On a 1 vCPU server that is real load; a replacement can send server copies only where the request already exists (add to cart, checkout, payment).

## Conclusions / best practices

- Behind page caching, turn the session off for guests (`pys_skip_session`).
- To drop its GA tag when the site has its own, use the `pys_pixel_disabled` filter, not the option.
- Read settings through the plugin and confirm which pixel fires from the page source and the pixel's stats.
