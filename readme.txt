=== Demando - Product Enquiry for WooCommerce ===
Contributors: motylanogha
Tags: woocommerce, product enquiry, ask a question, contact form, product question
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Requires Plugins: woocommerce
Stable tag: 1.1.11
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add an Ask a Question form to products that emails the store owner.

== Description ==

Demando adds an "Ask a question" button to your WooCommerce single product pages. When a shopper clicks it, a dialog opens with a short form (name, email, message). On submit, the question is emailed to you along with the product name and a link to it, so you can reply before the sale.

Nothing is stored in your database. Each enquiry is sent by email, and the shopper's address is used as the Reply-To header so you can answer straight from your inbox.

The code is on GitHub at [github.com/wppoland/demando](https://github.com/wppoland/demando) if you want to read it, report a bug, or send a patch.

= Documentation and links =

* **Documentation**: [plogins.com/demando/docs/](https://plogins.com/demando/docs/)
* **Plugin page**: [plogins.com/demando/](https://plogins.com/demando/)
* **Source code**: [github.com/wppoland/demando](https://github.com/wppoland/demando)
* **Bug reports and feature requests**: [github.com/wppoland/demando/issues](https://github.com/wppoland/demando/issues)


= Features =

* "Ask a question" button on single product pages, with a label you can change, placed after the add-to-cart button.
* The form opens in a native `<dialog>`: it traps focus while open, labels itself for screen readers, and skips its animation when the visitor prefers reduced motion.
* Enquiries go out through `wp_mail()` to whichever address you set (or your site admin email if you leave it blank), with the product name and its permalink in the body.
* Success and error messages appear inline, so there is no page reload.
* Spam handling: nonce check, a honeypot field, and a 30-second rate limit per visitor.
* Pick which of name, email and message are required, and edit the button, field labels, success/error text and email subject.
* Settings live under WooCommerce > Product Enquiry.
* The small CSS and JS load only on product pages. The plugin declares WooCommerce HPOS and Cart &amp; Checkout Blocks compatibility.

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Demando Pro ==

Demando Pro is a separate paid plugin that extends Demando.

Included in Demando:

* Ask a question button
* Accessible dialog
* Email delivery
* One-click reply
* Inline success and error

Demando Pro adds:

* Enquiry log
* Automatic reply
* File attachments
* Recipient routing
* HTML templates
* Enquiry topics

The free edition is not a trial and its features stay available without a time limit.

* **Demando Pro** - [plogins.com/demando-pro/](https://plogins.com/demando-pro/)
* **Compare editions and pricing** - [plogins.com/demando-pro/pricing/](https://plogins.com/demando-pro/pricing/)
* **PRO documentation** - [plogins.com/demando-pro/docs/](https://plogins.com/demando-pro/docs/)

== Installation ==

1. Upload the plugin to `/wp-content/plugins/demando`, or install via Plugins > Add New.
2. Activate it. WooCommerce must be active.
3. Go to WooCommerce > Product Enquiry to set the recipient email, button label and form options.

== Frequently Asked Questions ==

= Does it require WooCommerce? =

Yes. Demando adds its button to WooCommerce single product pages and uses WooCommerce product data.

= Where are enquiries stored? =

They are not. Each enquiry is emailed and nothing is written to your database.

= Where do enquiries get sent? =

To the recipient address you set on the settings page. If you leave it empty, your site's admin email is used.

= How is spam handled? =

Each submission is checked against a nonce and a hidden honeypot field, and a visitor can send at most one enquiry every 30 seconds.

= Can I customise the button label? =

Yes. Set the button text and form heading under **WooCommerce > Product Enquiry**.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== Screenshots ==

1. Ask a question form opened from a product page.
2. Settings under WooCommerce > Product Enquiry: recipient, button and form labels.
3. The enquiry form on a phone.

== External Services ==

Demando does not connect to any external service. Form submissions are sent to your own site over `admin-ajax.php` and never leave your server. Each enquiry is delivered with your site's own `wp_mail()` (WordPress core mail), using whatever mailer your site already has. The plugin stores only its own settings (the `enquire_settings` option) and a schema marker (`enquire_db_version`), plus a short-lived transient used for the per-visitor rate limit; enquiry content itself is not written to the database.

== Translations ==

Demando is fully translatable and ships the `demando.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Demando does not store enquiries: the name, email address and message a visitor submits are emailed to the configured recipient (the site admin email by default) through your site's own mail setup, and nothing is sent to external services.

Full details: [plogins.com/demando/privacy/](https://plogins.com/demando/privacy/)

== Changelog ==

= 1.1.11 =
* The enquiry dialog scrolls when the form is taller than the screen, so the Send button stays reachable on phones and short laptop screens.
* Dark dialog colours only on sites that declare dark mode support; light themes keep a light dialog when the visitor's device is set to dark.

= 1.1.10 =
* Removed an unused field from the PRO notice config that still carried old release wording.

= 1.1.9 =
* PRO notice on the settings screen: plainer wording and plain quotes in the feature cards.

= 1.1.8 =
* The settings screen intro names the plugin Demando (it still used the old name).

= 1.1.7 =
* Plugins list shows a shortcut to the settings screen.

= 1.1.6 =
* Fixed: an enquiry can only be sent about a product the visitor can see. Draft, private and password-protected products are refused like a missing product.

= 1.1.5 =
* Fixed: opening the enquiry form put keyboard focus on the Close button instead of the first field. The hidden spam-trap field counted as the first field; focus now goes to the first field a shopper can type in.

= 1.1.4 =
* Fixed: deleting the plugin on a multisite network now removes its settings from every site, not only the main one.

= 1.1.3 =
* Links point at the new plogins.com address and the renamed GitHub repository.

= 1.1.2 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.1.1 =
* The enquiry form checks its security token before reading any field, including the spam trap.

= 1.1.0 =
* Renamed to Demando. The WordPress.org review team asks a plugin name to lead with a distinctive, coined identifier rather than a generic descriptive word. Demando is Esperanto for a question. The text domain follows the name; the stored data, the settings and every hook are unchanged.

= 1.0.12 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: arrow glyphs in the admin menu paths, and in the strings handed to translators. An arrow inside a translatable string makes the glyph every translator's problem and changes the layout in any locale that drops it.

= 1.0.11 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.10 =
* Fixed: the enquiry form was always in English, whatever language your site runs in. The button label, the form title, the field labels, the send button, the success and error messages and the enquiry email subject were plain English text in a config file rather than translatable strings, so they never reached the translation template and no language pack could replace them. Saving the settings screen once wrote that English into the database, where nothing could reach it at all. They are translatable now, so they follow the site language as soon as a translation exists. Translations are delivered by WordPress.org language packs rather than bundled in this download, so the form stays English until a pack is published. Wording you typed yourself is untouched; a field still holding the old packaged English is cleared on update so the translated wording can take over.

= 1.0.9 =
* Renamed to Plogins Enquire - Product Enquiry for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.8 =
* Fixed: an add-on's extra enquiry-form fields were silently deleted before reaching the browser. The `enquire/form_fields` filter exists so an add-on can add a form control, and the template ran its output through `wp_kses_post()`, whose allow-list is for post content and has no `<input>`, `<select>` or `<option>`. Plogins Enquire Pro's file-attachment field was the first real use of the filter, and it never appeared on any product page as a result. The output now goes through an allow-list that keeps everything `wp_kses_post()` allows and adds the form controls the filter exists to carry.

= 1.0.7 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.6 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.5 =
* Clearing a text field on the settings page now really does bring back its packaged default wording, both in the field and on the product page. Before, the text you deleted came straight back on save.

= 1.0.3 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.1.2 =
* Renamed to Plogins Enquire for WooCommerce for a more distinctive plugin name.

= 0.1.1 =
* Adds extension hooks for form fields, validation, enquiry payload data and outgoing email arguments.
* Adds multipart form support so premium add-ons can attach files to enquiry emails.

= 0.1.0 =
* Initial release.
