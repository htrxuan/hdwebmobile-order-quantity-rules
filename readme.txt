=== HDWebmobile Order Quantity Rules ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: minimum order quantity, maximum quantity, quantity step, order limits, min max
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Set store-wide or per-product minimum, maximum and step quantities, enforced on the server on Classic and Block checkout, not only in the cart.

== Description ==

HDWebmobile Order Quantity Rules lets you set a store-wide minimum, maximum, and order-multiple ("must be ordered in packs of N") quantity, with the option to override any of these on an individual product.

= Key Features =
* Store-wide default minimum, maximum, and step (order-multiple) quantity
* Per-product overrides on the Inventory tab of any product
* Enforced identically on classic and block-based (Store API) cart and checkout
* A quantity hint shown right on the product page

= Technical & Security Highlights =
* **Enforced on your server.** Minimum and maximum quantities are checked when a product is added and again on the cart and at checkout.
* **No way around it.** The check also runs for quantity changes made through the block-based Cart and Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Rules apply per simple product, not per-variation
* No per-customer-role exceptions in this version

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-order-quantity-rules/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-order-quantity-rules/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-order-quantity-rules` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Quantity Rules** to set your store-wide defaults.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Quantities are checked on the server for the block-based and the classic Cart and Checkout alike.

= Will it work with my theme? =
It extends WooCommerce's own cart and checkout, so it follows your theme's styling on both classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Set store defaults =
Configure a default minimum, maximum, and step quantity that applies to every product.

= 2. Override per product =
Edit any product and set its own min/max/step on the General tab -- leave a field blank to keep the store default.

== Screenshots ==

1. The store-wide default settings.
2. Per-product overrides on the product edit screen.

== Changelog ==

= 1.0.0 =
* Initial release: store-wide and per-product min/max/step quantity rules, enforced at `woocommerce_check_cart_items` so no checkout path can bypass them.
