# CartFlows Cart Abandonment Recovery (WooCommerce)

**Use for:** Capturing the checkout form before an order is placed (email, phone, cart), abandoned and lost statuses, cart-restore links.
**Status:** Phased out (inherited)

**TL;DR:** The capture table is a plain, documented-by-reading table: PHP-serialized cart and form fields under `wcf_*` keys, statuses normal, abandoned, completed and lost. Anything that reads it (or replaces the plugin) can keep the table and its format, so downstream readers need no change.

## Setup & access

- Table `{prefix}cartflows_ca_cart_abandonment`: `id`, `checkout_id`, `email`, `cart_contents`, `cart_total`, `session_id` (32 hex, kept in the WooCommerce session as `wcf_session_id`), `other_fields`, `order_status` (normal, abandoned, completed, lost), `coupon_code`, `time` (site-local), `order_id`.
- Verified on `woo-cart-abandonment-recovery` 2.2.2.

## Scars & gotchas

- **`cart_contents` and `other_fields` are PHP-serialized, not JSON** - A JSON parse reads them as empty; that is how a first analysis concluded there were no phones. The form fields sit under `wcf_first_name`, `wcf_last_name`, `wcf_phone_number`, `wcf_location` ("country, city") and the billing and shipping `wcf_*` keys.

- **Old rows hold serialized `WC_Product` objects** - `cart_contents` is the whole cart, product objects included. Read it with `unserialize( $value, array( 'allowed_classes' => false ) )` and use only the item arrays (product_id, variation_id, variation, quantity).

- **It captures only once the email is valid** - The form is saved on typing (debounced) and on `updated_checkout`, but a phone without an email is never captured, even where the recovery runs on WhatsApp.

- **"Exclude orders" are the statuses that count as completed** - Despite its name, the `wcf_ca_excludes_orders` setting (for example processing, completed) is the list of order statuses that clear a capture, checked on `woocommerce_new_order` and the thank-you page. A card payment abandoned at the gateway (order pending) stays a capture and turns abandoned. With no recovery email sent, a completed capture is deleted, not marked.

- **Normal turns abandoned after 15 minutes, abandoned turns lost after 30 days** - Its job runs every 20 minutes (`wcf_ca_cut_off_time`, `wcf_ca_cart_lost_time`, `wcf_ca_scheduled_interval`).

- **Uninstalling keeps the tables unless "delete plugin data" is on** - `uninstall.php` only clears its scheduled job when `wcf_ca_delete_plugin_data` is not `on`. Force it off and export the tables before an uninstall you rely on.

## Conclusions / best practices

- To replace it without touching downstream readers, keep the table and write the same row format, statuses and session key; replace only the capture script, the status job, the completion on payment and the restore (done once as a must-use plugin).
