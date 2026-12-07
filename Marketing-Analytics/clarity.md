# Microsoft Clarity

**Use for:** Free session recordings and heatmaps on client storefronts.
**Status:** Active

## Setup & access

- Create the project at clarity.microsoft.com under the account that should own it, then add the tag. On Shopify the tag goes in theme code, never in GTM inside a custom pixel (see the session-recorder scar in `Ecommerce/shopify.md`): the pixel sandbox is a hidden iframe with no access to the storefront DOM, so a session recorder cannot see the page.

## Scars & gotchas

- **Check a project ID before installing it** - `https://www.clarity.ms/tag/<id>` answers 200 with the ID in the body for a real project, and 204 with an empty body for a wrong one. A real project's ID returned 200 (a few hundred bytes, the ID inside); the same ID with one character changed returned 204.

- **The standard loader never contains the string `clarity.ms/tag/<id>`** - It builds the URL as `"https://www.clarity.ms/tag/"+i` and passes the ID as an argument (`"clarity", "script", "<id>"`). Grepping a live page for the full URL reports the tag missing when it is there; grep for `clarity.ms/tag/` and for the ID separately.

- **Since 2025-10-31 Clarity runs without cookies for visitors from the EEA, the UK and Switzerland unless the site sends a consent signal** - The signal is the Consent API (`clarity('consentv2', ...)`), a supported CMP, or Google Consent Mode. Without it, recordings and funnels for those visitors are limited, and a refusal deletes Clarity cookies already set. Per Microsoft Learn, "Clarity consent management".

- **On Shopify it records the storefront and the cart, never Shopify's checkout** - Diagnose checkout drop-off from GA4's checkout steps (`begin_checkout`, `add_shipping_info`, `add_payment_info`) instead.

- **Recordings and heatmaps show digits as boxes** - In Clarity's player a promo bar drew its digits as small empty boxes (a two-digit percentage came out as two boxes and a percent sign, a slide counter as a box, a slash and a box), while the live page showed the real numbers in a real browser. Clarity's default masking hides the numbers; it is not a font or theme bug. Check the live page before fixing anything. To see prices in recordings, unmask those elements (`data-clarity-unmask="true"`).

## Conclusions / best practices

- Wrap the tag in `{%- unless request.design_mode -%}` so theme-editor sessions are not recorded.
- Pick one install path, the theme tag or Clarity's own "Install on Shopify" integration, never both, or the page loads Clarity twice.
