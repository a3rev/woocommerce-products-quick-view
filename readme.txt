=== Products Quick View for WooCommerce ===
Contributors: a3rev, nguyencongtuan
Tags: WooCommerce, WooCommerce Quick View, Quick View, WooCommerce Products Quick View.
Requires at least: 6.0
Tested up to: 7.2
Stable tag: 2.5.3
License: GPLv3
License URI: http://www.gnu.org/licenses/gpl-3.0.html

Add Quick View feature to all product cards on shop, category, tag pages. Opens full product page content, add to cart without leaving the page.

== DESCRIPTION ==

Products Quick View for WooCommerce gives your customers a true supermarket shopping experience. In a supermarket shoppers browse products on the shelves, picking up the ones they are interested up, reading all the relevant information and either adding the item to their cart or putting it back on the shelf and continuing to browser. You can now give your customer exactly the same experience with WooCommerce Products Quick View.

While browsing products anywhere in your store - shop page / category pages / tag pages they see a product that interests them - instead of clicking 'More Details' and going to another page to view all the product information and images they click Quick View and see it all in a pop-up right there on their screen. This is the sequence

* See something of interest - Pick it up from the shelf (Open the product in the pop-up)
* View all the products information and make a buying decision
* Either add the item to the shopping basket (Add to Cart)
* Or put the item back on the shelf and continue to browse (close the pop-up)

It is quick easy and incredibly convenient for your customers and will create more sales.

= QUICK VIEW FEATURES =

* Works on any legacy or block theme.
* 2 choices of Quick pop-ups opens - full page content in pop-up or Custom pop-up.
* Fully mobile responsive 
* Show Quick View as a button or hyperlink text (fully customizable without writing any code)
* All product page features added by plugins work within the pop-up.
* Show Quick View on hover over image or show as button or linked text under the image.
* Mobile device optimized - all tablets and phones
* NEW! Pop up now shows the On Sale banner over images in the gallery

= BUTTON DISPLAY OPTIONS =

* Option to show Quick View as a Button or Hyper linked text under the product image.
* When placed under the image Quick View is visible all of the time.
* a3rev Button creator, for creating the perfect style without touching the theme code.
* a3rev Button style transparency setting.
* a3rev Hyperlink text creator - Simple point click settings to create an eye catching clickable link.
* Quick View button has 3 Positional settings Top, Center or bottom of the image.

= *NEW! Quick View Block =

Using a block theme? Use the Quick View Block to add quick view to your product cards.

= ADVANCED POP UP CONTROLS =

* Select pop-up open and close transition effect.
* Set pop-up opening / closing speed.
* Set pop-up background overlay colour with WYSIWYG colour picker.
* Fix pop-up or allow it to scroll with the screen content
* Same day priority Pro License support and auto updates from the a3API.

= MORE FEATURES =

* Fancybox pop-up tool - can't be blocked by browser pop-up settings.
* Pop-up opens in 0.300 of a second and closes instantly.
* SEO tracking - Your analytics tracking code e.g. Google records every view.
* Add to Cart , View Cart all work within the pop-up.

= PREMIUM VERSION =

There is a Premium version of this plugin that offers more advanced features if required.
* [Quick View Ultimate](http://a3rev.com/shop/woocommerce-quick-view-ultimate/)

= CONTRIBUTE =

When you download Products Quick View for WooCommerce, you join our the a3rev Software community. Regardless of if you are a WordPress beginner or experienced developer if you are interested in contributing to the future development of this plugin head over to the Products Quick View[GitHub Repository](https://github.com/a3rev/woocommerce-products-quick-view) to find out how you can contribute.

Want to add a new language? You can contribute via [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/woocommerce-products-quick-view)


== Installation ==

= Minimum Requirements =

* PHP version 7.4 or greater is recommended
* MySQL version 5.6 or greater is recommended

= Automatic installation =

Automatic installation is the easiest option as WordPress handles the file transfers itself and you don't even need to leave your web browser. To do an automatic install of Products Quick View, log in to your WordPress admin panel, navigate to the Plugins menu and click Add New. Search Products Quick View for WooCommerce and click install. Or download the plugin from wordpress.org and click the upload sub nav item and use the WordPress plugins uploader to upload the plugin from your computer and unpack it and install it for you.

= Manual installation =

The manual installation method involves downloading our plugin and uploading it to your web server via your favourite FTP application.

1. Download the plugin file to your computer and unzip it
2. Using an FTP program, or your hosting control panel, upload the unzipped plugin folder to your WordPress installations wp-content/plugins/ directory.
3. Activate the plugin from the Plugins menu within the WordPress admin.


== Usage ==

1. Install and activate the plugin

2. On wp-admin go to the WooCommerce > Quick View Menu

3. Go to Quick View sub menu Settings - Turn the Quick View Feature ON.

4. Make your settings and style the Quick View Button or hypertext link.

5. Have fun.

== Frequently Asked Questions ==

= When can I use this plugin? =

On any WordPress install that has the WooCommerce plugin installed and activated.

== Screenshots ==

1. Quick view on a product page as it shows on a widescreen.


== Changelog ==

= 2.5.3 - 2026/12/23 =
* This maintenance release has security hardening plus compatibility with WordPress 7.2 and WooCommerce 11.4 - please run this update now.
* Security - Tightened input and permission checks on the Quick View button, the popup and the settings page
* Security - Escape button text and style settings where they are printed
* Security - Hardened the variation and add to cart scripts of the popup
* Tweak - The Quick View popup of a password protected product now shows the password form
* Tweak - Products with the catalog visibility Hidden no longer show a Quick View button
* Fix - Quick View now opens for products with the catalog visibility Search results only
* Tweak - Tested for compatibility with WordPress 7.2
* Tweak - Tested for compatibility with WooCommerce 11.4

= 2.5.2 - 2026/12/10 =
* Fix - WordPress 7.2: the a3 menu icon in the admin sidebar now lines up with its label instead of sitting too high
* Tweak - The admin menu stylesheet now loads with the plugin version, so browsers fetch the updated file after each update
* Tweak - Tested for compatibility with WordPress 7.2
* Tweak - Tested for compatibility with WooCommerce 11.3

= 2.5.1 - 2026/07/02 =
* Security - Add capability check to the shared admin AJAX event handler
* Security - Validate the requested product before rendering it in the Quick View popup
* Security - Escape reflected request values and stored settings in the Quick View output
* Security - Remove the SSL-verification bypass on outbound Google API requests
* Fix - Fixed the cart page URL not being output in the grouped-product Quick View script

= 2.5.0 - 2026/03/31 =
* This maintenance release has bug fixes and compatibility with WordPress 7.0, WooCommerce 10.6
* Tweak - Tested for compatibility with WordPress 7.0
* Tweak - Tested for compatibility with WooCommerce 10.6
* Tweak - Update Blocks for compatibility with WordPress 7.0 Block Editor
* Tweak - Improved plugin initialization sequence for better reliability
* Fix - Resolved PHP warnings on image size registration when settings are not yet saved
* Fix - Resolved admin interface loading issue on taxonomy edit pages
* Framework - Updated LESS compiler for compatibility with PHP 8.2 onwards

= 2.4.0 - 2025/04/22 =
* This feature release adds a Quick View Block, support for showing the Sale Badge on the popup and compatibility WordPress 6.8 and WooCommerce 9.8
* Feature - Define Quick View block for Gutenberg
* Feature - Add support for showing the sale badge on Quick View Popup
* Tweak - Update plugin settings for support 3rd theme with different classname to trigger click Quick View button
* Tweak - Tested for compatibility with WordPress 6.8
* Tweak - Tested for compatibility with WooCommerce 9.8
* Tweak - Update readme file description with the new features.
* Tweak - Update plugin docs

= 2.3.2 - 2024/07/13 =
* This release has various tweaks for compatibility with WordPress 6.6 and WooCommerce 8.9.3.
* Tweak - Tested for compatibility with WordPress 6.6
* Tweak - Tested for compatibility with WooCommerce 8.9.3

= Earlier versions =

The full changelog, back to 1.0.0, is in [changelog.txt](https://plugins.svn.wordpress.org/woocommerce-products-quick-view/trunk/changelog.txt).

== Upgrade Notice ==

= 2.5.3 =
This maintenance release has security hardening for the Quick View popup and the settings page - please run this update now.

= 2.5.2 =
This maintenance release fixes the position of the a3 menu icon in the admin sidebar on WordPress 7.2, and has compatibility with WordPress 7.2 and WooCommerce 11.3.

= 2.5.1 =
This release includes security hardening for the Quick View AJAX endpoints and admin settings.

= 2.5.0 =
This maintenance release has bug fixes and compatibility with WordPress 7.0, WooCommerce 10.6

= 2.4.0 =
This feature release adds a Quick View Block, support for showing the Sale Badge on the popup and compatibility WordPress 6.8 and WooCommerce 9.8

= 2.3.2 =
This release has various tweaks for compatibility with WordPress 6.6 and WooCommerce 8.9.3

= 2.3.1 =
This maintenance release has plugin framework updates for compatibility with PHP 8.1 onwards, plus compatibility with WordPress 6.4.1 and WooCommerce 8.2

= 2.3.0 =
This release is a security hardening tweak plus compatibility with WordPress 6.3 and WooCommerce 8.0

= 2.2.0 =
This release has compatibility with WordPress 6.2.0, WooCommerce 7.6.0 plus declared compatibility with WooCommerce HPOS.

= 2.1.0 =
This feature release removes the fontawesome lib and replaces icons with SVGs plus adds Default Topography option to font controls and has compatibility with WooCommerce 7.2

= 2.0.3 =
This maintenance release has 1 bug fix and compatibility with WooCommerce 7.1

= 2.0.2 =
This maintenance release has a security vulnerability patch, plus compatibility with WordPress major version 6.1.0 and WooCommerce version 7.0

= 2.0.1 =
This release fixes a bug with the just released version 2.0.0

= 2.0.0 =
This release is for compatibility with WordPress major version 6.0 and WooCommerce version 6.5.1. It and includes various code tweaks and tweaks to harden security.

= 1.10.0 =
This release has a new Google Fonts API Validation feature plus compatibility with WordPress 5.9 and WooCommerce 6.1.1

= 1.9.12 =
This maintenance release has check for compatibility with PHP version 8.x and WooCommerce 5.9

= 1.9.11 =
This maintenance release has code tweaks for compatibility with WordPress Major version 5.8, WooCommerce version 5.5.1 and some Security Hardening.

= 1.9.9 =
This maintenance release updates 23 deprecated jQuery functions for compatibility with the latest version of jQuery in WordPress 5.7

= 1.9.8 =
This maintenance release is for compatibility with WordPress 5.7 and WooCommerce 5.1

= 1.9.7 =
This maintenance release is for compatibility with WooCommerce major version 4.9.0

= 1.9.6 =
This is an important maintenance release that updates our scripts for compatibility with the latest version of jQuery released in WordPress 5.6

= 1.9.5 =
* This maintenance release is for compatibility with WooCommerce 4.8.0

= 1.9.4 =
This maintenance release has tweaks and a fix for compatibility with WordPress major version 5.6, WooCommerce 4.7.1 and PHP 7.4.8

= 1.9.3 =
This maintenance release is for compatibility with WordPress major version 5.5 and WooCommerce 4.3.1.

= 1.9.2 =
This maintenance release has a fix for Fatal Error when product variations do not have a price entered, plus compatibility with WooCommerce 4.3 and WordPress 5.4.2

= 1.9.1 =
This maintenance release is for compatibility with WordPress 5.4, WooCommerce 4.0.1, Travis CI build unit test for compliance with WordPress PHP coding standards and PHP tweaks for compatibility with PHP v 7.0 to 7.4

= 1.9.0 =
This feature release upgrades the plugins PHP to Composer Dependency Manager, a full security review plus compatibility with WordPress 5.3.0 and WooCommerce 3.8.1

= 1.8.8 =
This upgrade is for compatibility with Responsi Framework 7.6.0. IMPORTANT! Be sure that you have upgraded to Responsi 7.6.0 BEFORE you run this upgrade

= 1.8.7 =
This is a maintenance upgrade to fix a potentially fatal error conflict with sites running PHP 7.3 plus compatibility with WordPress v 5.2.2 and WooCommerce 3.6.4

= 1.8.6 =
This maintenance update has tweaks for compatibility with WordPress 5.2.0 and WooCommerce 3.6.0 major new versions whilst maintaining backward compatibility

= 1.8.5 =
This maintenance update is for compatibility with WordPress 5.0.2, WooCommerce 3.5.3 and PHP 7.3. It also includes performance updates to the plugin framework.

= 1.8.4 =
Maintenance Update. Compatibility with WooCommerce 3.4.0, WordPress 4.9.6 and the new GDPR compliance requirements for users in the EU

= 1.8.3 =
Maintenance Update. This version updates the Plugin Framework to v 2.0.2, adds full compatibility with a3rev Dashboard, WordPress v 4.9.4 and WooCoomerce v 3.3.1

= 1.8.2 =
Maintenance Update. 1 bug fix for conflict with 3rd party plugin pop ups and compatibility with WordPress 4.9.2

= 1.8.1 = 
Maintenance Update. 1 major code tweak and 1 bug fix with the prettyPhoto pop up script.

= 1.8.0 =
Feature Upgrade. Added full support for WooCommerce default product gallery including zoom feature and variation images. Compatibility with WordPress 4.9.1 and WooCommerce 3.2.6

= 1.7.2 =
Maintenance Upgrade. Tweaks for compatibility with WooCommerce 3.2.0 and WordPress 4.8.2

= 1.7.1 =
Maintenance Update. 3 code tweaks and 1 bug fix for compatibility with WooCommerce version 3.1.0

= 1.7.0 =
Feature Update. 3 code tweaks for compatibility with WordPress major version 4.8.0 and WooCommerce version 3.0.7 plus launch of public Github repo for source code

= 1.6.1 =
Maintenance Update. 5 major code tweaks and 1 bug fix for compatibility with WooCommerce version 3.0.4 and backwards and WordPress 4.7.4

= 1.6.0 =
Feature Upgrade. Added PrettyPhoto pop up, depreciated FancyBox pop up, 9 Code Tweaks for compatibility with WordPress 4.7.2 and WooCommerce 2.6.14

= 1.5.1 =
Maintenance Update. 1 bug fix for full compatibility with WooCoomerce version 2.6.6

= 1.5.0 =
Massive Feature Upgrade! 8 new features, 8 major code tweaks (see changelog) plus full compatibility with WordPress 4.6 and WooCommerce 2.6.4

= 1.4.1 =
Maintenance Update. 3 bug fixes plus 2 major tweaks for full compatibility with WooCommerce major version 2.6.0, version 2.6.1 and WordPress version 4.5.2

= 1.4.0 =
Feature Upgrade. Major upgrade of Custom Template Dynamic Product Gallery, plus 6 Tweaks, 4 bug fixes for full compatibility with upcoming major WordPress 4.5.0 version and WooCommerce version 2.5.5

= 1.3.0 =
Major Feature upgrade with 9 new features 9 major code tweaks and 1 bug fix for full compatibility with WordPress 4.4.1 and WooCommerce 2.5.1

= 1.2.5 = 
Major Maintenance Upgrade. 3 Code Tweaks plus 4 bug fixes for full compatibility with WordPress v 4.3.0 and WooCommerce v 2.4.4

= 1.2.4 =
Important Maintenance Upgrade. 2 x major a3rev Plugin Framework Security Hardening Tweaks plus 1 https bug fix and full compatibility with WooCommerce 2.3.10 and WordPress 4.2.2

= 1.2.3 =
Maintenance Update. 1 Bug fix for full compatibility with PHP caching plugins and full compatibility with WordPress version 4.2.1

= 1.2.2 =
Maintenance upgrade. Code tweaks for full compatibility with WordPress 4.2.0 and WooCommerce 2.3.8

= 1.2.1 =
Upgrade now for full compatibility with WooCommerce Version 2.3.7 and WordPress version 4.1.1

= 1.2.0 =
Maintenance Update.Full compatibility with WooCommerce major version release 2.3.0 with backward compatibility to WooCommerce v 2.2.0 and full compatibility with WordPress v4.1

= 1.1.1 =
Upgrade now for 1 Sass bug fix and full compatibility with WooCommerce Version 2.2.2

= 1.1.0 =
Major Version upgrade. Full CSS conversion to Sass and full compatibility with WordPress v4.0 and WooCommerce v2.2

= 1.0.6.4 =
Upgrade now for a framework code tweak that makes your plugin fully compatibile with WooCommerce Version 2.1.11 and backwards.

= 1.0.6.3 =
Update your plugin for a Framework code tweak and full compatibility with WooCommerce version 2.1.10

= 1.0.6.2 =
Update your plugin now for 3 new a3rev plugin framework code tweaks.

= 1.0.6.1 =
Upgrade now for a Quick View Fancybox scroll bug fix in iOS Mobile operating system.

= 1.0.6 =
Upgrade now for new features. Full Button styling options. Quick View as button or Hyperlink text under product images. Full compatibility with WooCommerce 2.1.9

= 1.0.5.1 =
Update now for 4 Tweaks and full compatibility with WooCommerce Version version 2.1.8 and WordPress Version 3.9.1

= 1.0.5 =
Upgrade now for full compatibility with WooCommerce Version 2.1 and WordPress version 3.8.1. Includes full backward compatibly with WooCommerce versions 2.0 to 2.0.20. Major pop-up display in mobiles rework.

= 1.0.4 =
Upgrade now for full a3rev Plugin Framework compatibility with WordPress version 3.8.0 and backwards. New admin interface full mobile and tablet responsive display.

= 1.0.3 =
Upgrade now for another admin panel intuitive app interface feature plus a Radio switch bug fix and Android platform bug fix

= 1.0.2 =
Upgrade now to get the all new admin panel app interface. PayPal checkout in pop-up bug fix and browser protocol bug fix.

= 1.0.0 =
Upgrade now for one new bug fix

