# WordPress (core, Yoast, mu-plugins)

**Use for:** Inherited client sites. Our code goes in must-use plugins, content stays in the app.
**Status:** Active (inherited)

**TL;DR:** Redirect old URLs from a must-use plugin on `wp` at priority 0, firing on 404 or attachment matches, so Yoast does not send them to a raw image first. Keep data files out of the mu-plugins root.

## Setup & access

- WP-CLI over SSH as the host's master user (Cloudways: see Infra/cloudways.md). `wp eval-file <file> <args> --user=<admin>` for anything that checks capabilities.

## Scars & gotchas

- **Old URLs that match an attachment slug skip a 404-based redirect** - After merging two sites, two old Hebrew URLs from the retired site were not 404s on the store: WordPress resolved the last segment to an image attachment, and Yoast's "redirect attachment URLs to the attachment itself" sent visitors to the raw `.jpg` on `wp` priority 1, before `template_redirect` ran. Hook the redirect on `wp` at priority 0 and fire when `is_404() || is_attachment()`. Verify every old sitemap URL against the expected target, not just "got a 301": 10 of 137 went to images first time.

- **Every PHP file in the mu-plugins root is loaded as a plugin** - A data file returning an array (`redirects-map.php`) sat next to the plugin and showed up in `wp plugin list --status=must-use`. Put data and includes in a subfolder (`mu-plugins/<name>/`); subfolders are not auto-loaded.

- **`wp_redirect` percent-encodes UTF-8 in uppercase; slugs are stored lowercase** - Hebrew targets come out as `%D7%9E...` while WordPress stores `%d7%9e...`. Encode the path yourself and lowercase the hex to avoid a second canonical hop.

- **`wp search-replace --regex` on a large DB is slow and counts revisions** - On a 1.3 GB WooCommerce DB each regex pass took 3-4 minutes and reported ~600 replacements for a link that appeared 8 times in published content: revisions and their meta are included. Run passes in the background, export the DB first, and measure success on published content only.

- **all-404-redirect-to-homepage kills WordPress's own old-slug redirects** - The plugin hooks `wp` at priority 10 and sends every 404 to the home page, so `wp_old_slug_redirect` (on `template_redirect`) never runs: 116 stored `_wp_old_slug` values on one store had been dead for months and 36 of them were still linked from the site. It also hides internal broken links from Broken Link Checker, which sees a 301 to a 200. Any redirect of your own has to run on `wp` before priority 10.

- **Bulk slug change: only published posts and products get an old-slug record** - `wp_update_post` adds `_wp_old_slug` for non-hierarchical post types only; pages and terms get nothing. Changing a few hundred Hebrew slugs to English on a store needed its own map (old path from the live permalink before, new path predicted, then checked against the live permalink after), shipped as a mu-plugin that is inert until the old path 404s. Deploy the redirect first, then change the slugs.

- **JetEngine Query Builder stores WooCommerce category filters by slug** - A `wc-product-query` keeps `category` as decoded term slugs inside `{prefix}jet_post_types.args` (serialized). Renaming a category slug silently empties that listing. Search `jet_post_types` for every slug you change and rewrite it there.

- **Broken Link Checker false positives: Instagram and Waze** - instagram.com answers its bot with a 302 to the login page and `ul.waze.com` answers 307, so BLC mails "broken link" for valid links. It also scans `post_content`, which on Elementor pages is a stale fallback copy, so it reports links visitors never see. Add both hosts to the exclusion list.

- **`wp option list --search` takes shell wildcards, not SQL** - `--search='woocommerce_wlr%'` silently returns nothing; write `--search='woocommerce_wlr*'` (`*` and `?`).

- **`wp eval-file` runs the file inside a function: its top-level variables are locals, not globals** - A test script set `$clock` at the top and a filter closure read it with `global $clock`: the closure saw null, the clock never moved, and every case ran at the real time. In any script passed to `wp eval-file` (stdin `-` included), share state through `$GLOBALS['name']`.

- **`wp option delete` exits 0 when the option does not exist** - A step that logged "option deleted" after `&&` claimed the deletion again on every rerun. Check with `wp option get` first: it exits 1 when the option is missing.

- **`wp config set` repeats the value in its success line, `--quiet` included** - Writing a generated secret this way puts it in the log. Generate it in PHP on the server and call `WP_CLI::runcommand( 'config set NAME <value> --type=constant', array( 'launch' => false, 'exit_error' => false, 'return' => 'all' ) )`, then check `return_code`. The command also needs WordPress's `/* That's all, stop editing!` line in wp-config.php ("Unable to locate placement anchor").

- **`wp_authenticate()` trims the password and treats `'0'` as empty** - Then `empty_password` comes back, and that code (like `empty_username`) never fires `wp_login_failed`. A login limiter that counts a try before checking it must skip the same cases with `empty()`, or a password of `0` fills the counter and nothing ever releases it.

- **Opening wp-login.php while logged in shows the login form** - The auth cookie's path is /wp-admin, so it never reaches wp-login.php; only the logged_in cookie does, and `wp_authenticate_cookie` sees nothing. Do not expect a redirect to wp-admin there.

- **Never pass a user ID to `wp_check_password()` for anything but the login password** - For a short (MD5-length) hash it calls `wp_set_password()` with the checked string, so checking a backup code with the user's ID can replace the login password. Check other secrets without the ID.

- **Without a 404-to-home plugin, author archives tell real users from unknown ones** - `WP::handle_404()` answers 200 for any slug that matches a user, posts or not, and 404 for the rest; redirecting only the real ones keeps the oracle. Give both the site's 404: `$wp_query->set_404(); status_header( 404 ); nocache_headers();` on `template_redirect` at priority 1, before `redirect_canonical`.

- **`login_header()` exists only inside wp-login.php** - Code that finishes a login from the `authenticate` filter also runs under WooCommerce's My Account handler (`wp_loaded`), where calling `login_header()` is a fatal error. Check `function_exists( 'login_header' )` or `$GLOBALS['pagenow']` first.

- **`wp_insert_user()` fires `set_user_role` for every new user** - The old roles are empty, so a handler on role changes also runs for every sign-up. Compare the old and new roles before acting.

- **The admin bar writes its logout link with single quotes** - The link looks like `href='.../wp-login.php?action=logout&#038;_wpnonce=...'`, and a bare `?action=logout` with no nonce answers 403. Test tools have to match both quote styles and unescape the `&#038;`.

- **Running `apply_filters('rest_pre_dispatch', ...)` by hand with a null server fatals in Elementor** - Elementor hooks `rest_pre_dispatch` with a parameter typed `WP_REST_Server`, so a test that passes `null` dies with a TypeError and leaves a PHP Fatal in debug.log (which then fails the site check). Test your own callback directly (keep a reference to it, or pull it from the hook with `ReflectionFunction`) instead of running the whole filter chain.

- **Core updates itself even with plugin auto-updates off** - After a database import, the options `auto_update_core_major`, `auto_update_core_minor` and `auto_update_core_dev` were all `enabled`, and wp-config set no `WP_AUTO_UPDATE_CORE`. WordPress installed a minor release from wp-cron, outside any update gate, and mailed the admin address afterwards. The roughly 20 s of maintenance answered a buyer's payment return with a 503 one second after the gateway's notify got through: the order was fine, the buyer saw the maintenance page. A "no auto-updates" policy needs core switched off explicitly (`define( 'WP_AUTO_UPDATE_CORE', false )` or the `automatic_updater_disabled` filter); read `wp option get auto_update_core_major` on every takeover.

- **Placeholder salts in wp-config.php move the real ones into the database** - While the eight `AUTH_KEY` to `NONCE_SALT` constants still read `put your unique phrase here`, `wp_salt()` generates its own keys and salts and stores them as site options (`auth_key`, `auth_salt`, `logged_in_key`, ...). Every database dump and every copy of the site then carries what signs the login cookies. The inherited wp-config came that way from the old host. Back up wp-config.php, run `wp config shuffle-salts` (real constants, everyone logs in again once), and check a login afterwards.

## Conclusions / best practices

- Map retired URLs in a CSV (source of truth), generate the PHP map from it, and test every URL from the old sitemap (`wp-sitemap.xml` lists posts, pages, CPTs and taxonomies) against the expected target.
- Enforce a staff second factor at the session layer too: a `session_token_manager` subclass of `WP_User_Meta_Session_Tokens` whose `get_session()` returns null for staff sessions without a mark, the mark set in `attach_session_information` only when the second step passed, and carried over only from a validated marked session (`auth_cookie_valid` hands you the token). Any plugin path that calls `wp_set_auth_cookie()` for a staff user (registration, resets, an auth-bypass bug) then yields a session WordPress refuses. Tested with crafted cookies on wp-admin, REST and admin-ajax.
- Security counters belong in the database, not the object cache (a flush or an eviction resets them): `INSERT IGNORE` the row, then `UPDATE ... SET v = CONCAT( LAST_INSERT_ID( <new count> ), '|', <window end> )` and `SELECT LAST_INSERT_ID()` give every parallel request its own exact number (20 parallel processes got 1 to 20).
