# Lionwheel (domestic deliveries, Israel)

**Use for:** Creating courier deliveries for Israeli addresses from an order system, with a tracking link back.
**Status:** Phased out (replaced by Shipper Global)

## Setup & access

- API docs: https://github.com/lionwheel/api. Base `https://members.lionwheel.com/api/v1`. Auth is `?key=<token>` in the query string (customer tokens start with `c_key_`; courier-company tokens also need `company_id`). A sandbox key is available from the vendor's support on request.
- Create a delivery: `POST /tasks/create?key=...` with `pickup_at`, `original_order_id`, `destination_city`, `destination_street`, `destination_number`, `destination_recipient_name`, `destination_phone` (all required), plus zip, floor, apartment, notes, email. Response carries `task_id`, `public_id`, `tracking_link`, `barcode`, `label`.
- Webhooks: URL and statuses at Organization > API in the members dashboard; payload mirrors the create response.
- Shopify app "Local Delivery - LionWheel" exists (free up to 20 deliveries, then $79/$199/$499 per month). It is built for route planning and a delivery date picker; tracking write-back and auto-fulfilment are not documented.

## Scars & gotchas

- **The key travels in the URL** - never log the request URL; log the body with the phone masked.

- **Street and house number go in separately** - Lionwheel wants them apart; Shopify gives one `address1`. Split on a trailing number (Israeli convention), fall back to a leading number, and put the raw line in `notes` when neither matches. Phone is required too, Shopify can leave it empty, so skip and tag rather than send a blank.

- **`pickup_at` format and duplicate handling on `original_order_id` are unverified** - not tested against the API.

## Conclusions / best practices

- Prefer the API from Trigger.dev over the Shopify app when you need country routing, tracking write-back, or a free tier: the app is a route-planning product with a monthly fee.
