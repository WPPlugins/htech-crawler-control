=== HTech Crawler Control ===
Contributors: htechso
Tags: robots.txt, web crawlers, crawler control, seo
Requires at least: 6.4
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Manage crawler directives in your virtual robots.txt without editing server files.

== Description ==
Choose Default, Allow or Block for twelve crawler tokens. Default leaves existing rules unchanged. Existing explicit crawler groups take precedence. Allow creates a specific group which can bypass wildcard restrictions; review your rules carefully. Robots.txt is voluntary and does not protect private content. Physical robots.txt files and other plugins may override virtual output. No external requests or telemetry.

Documentation: https://www.htech-solutions.com/wordpress-plugins.html

== Installation ==
1. Upload the plugin ZIP and activate it.
2. Open Settings > Crawler Control.
3. Save your choices and inspect the preview and public robots.txt.

== Frequently Asked Questions ==
= Does this enforce crawler blocking? =
No. Crawlers must voluntarily honor robots.txt.
= Does this edit physical files? =
No. It filters WordPress virtual robots.txt only.
= What happens on activation? =
All settings default to unchanged.

== Changelog ==
= 1.0.0 =
* Initial release.
