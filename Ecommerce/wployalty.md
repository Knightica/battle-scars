# WPLoyalty (WooCommerce points and rewards)

**Use for:** Points on purchases, points-to-discount conversion, loyalty emails.
**Status:** Active (inherited)

**TL;DR:** Most WPLoyalty emails only fire when a matching campaign, reward or level exists, while WooCommerce > Emails shows all of them Enabled. Read the program's configuration before trusting the Emails page or designing templates.

## Setup & access

- Data: `{prefix}wlr_earn_campaign` (campaigns), `wlr_rewards`, `wlr_levels`, `wlr_earn_campaign_transaction` (credits and debits by `action_type`), `wlr_user_rewards`, `wlr_expire_points`. Timestamps are Unix integers.
- Verified on WPLoyalty Pro 1.4.1.
- Emails are WooCommerce email classes (`WlrEarnPointEmail`, `WlrEarnRewardEmail`, `WlrExpireEmail`, `WlrPointExpireEmail`, `WlrBirthdayEmail`, `WlrNewLevelEmail`); settings in `woocommerce_wlr_<id>_settings`, main settings in `wlr_settings`. List them with `WC()->mailer()->get_emails()`.

## Scars & gotchas

- **"Reward earned" never fires on a points-only program** - `wlr_earn_reward_email` hangs on `wlr_after_add_earn_reward`, fired only when a campaign awards a reward directly. Converting points to a discount at checkout (a `points_conversion` reward) creates a `wlr-xxx-xxx` coupon and sends nothing. A store with a single `point_for_purchase` campaign never sent it.

- **Point-expiry email dates live on each earning row** - `wlr_expire_points` keeps `expire_date` and `expire_email_date` per earning, and `is_expire_email_send` flips to 1 when sent. In one program points expired 365 days after earning and the email went 14 days before; points expiry itself is the `wlr_expire_point_active` option. The first expiry email appears only a year after launch, so it looks dead in an early audit.

- **Birthday and level emails stay silent without a birthday campaign or levels** - enabled in WooCommerce > Emails, but nothing sends unless `wlr_earn_campaign` has a birthday campaign and `wlr_levels` has rows.

- **Points are earned at the status in `wlr_settings.wlr_earning_status`** - set to `processing`, the points email lands right after payment, next to the order confirmation, and only for logged-in customers.

- **Email templates, placeholders and coupon orders** - theme overrides go in `<theme>/wployalty/emails/<file>.php` (template path `wployalty`, base `WLR_PLUGIN_PATH . 'templates/'`). The `{wlr_*}` placeholders are swapped by `format_string()` inside `get_content_html()`, before WooCommerce inlines the CSS, so they work anywhere in the HTML, links included. `{wlr_earn_point_or_reward}` prints the English word "points" whatever the points label: use `{wlr_earn_point}` with your own label. With `wlr_settings.allow_earning_when_coupon = no` only an order that redeems points earns nothing (see the next scar).

- **`allow_earning_when_coupon = no` only stops earning when a WPLoyalty reward coupon is on the order, not for other codes** - `Base::isAllowEarningWhenCoupon()` returns true unless one of the applied codes is a loyalty coupon (`is_loyalty_coupon`, the `WLR-` codes), and the filter `wlr_is_allow_earning_when_coupon` defaults to true. On the last 60 live orders of one store, those that used other codes (a partner code, a seasonal promo, a first-order code) all earned points while the setting was `no`; only an order that redeems points earns nothing. With `is_earn_point_after_discount = yes` the points come from the total after the discount. The purchase rate is the `wlr_earn_campaign.point_rule` JSON (`earn_point` per `wlr_point_earn_price`, e.g. 1 per 50); a `$wpdb->update` of it takes effect at once. Check credit rows in `wlr_earn_campaign_transaction` by `order_id` before telling a client what earns.

## Conclusions / best practices

- Before an email redesign, map which loyalty emails can fire from campaigns, rewards and levels, and count real sends from the transaction tables.
