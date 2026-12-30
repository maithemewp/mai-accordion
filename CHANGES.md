# Changelog

## 1.6.8 (12/30/26)
* Fixed: On PHP older than 8.1 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 1.6.7 (12/6/26)
* Changed: Requires PHP 8.1 or newer.
* Changed: Updated the plugin updater to version 6.0.

## 1.6.6 (5/27/26)
* Changed: Updated the updater for PHP 8.4 support.

## 1.6.5 (5/27/26)
* Changed: Updated blocks to Block API v3 for WP 6.9 compatibility.

## 1.6.4 (5/12/26)
* Fixed: FAQ schema output was invalid — `mainEntity` was wrapped in an extra array.
* Changed: Updated the updater.

## 1.6.3 (12/5/24)
* Changed: Updated the updater.

## 1.6.2 (4/11/24)
* Changed: Updated the updater.
* Fixed: Converted to base64 encoded svg in CSS so parsing the DOM doesn't cause issues.

## 1.6.1 (12/11/23)
* Fixed: Custom id and classes were not correctly added to the accordion markup.

## 1.6.0 (11/27/23)
* Added: New FAQ schema option for better SEO via structured data.
* Changed: Better handling of inline css.
* Changed: Converts block registration to metadata via block.json.
* Changed: Updated the updater.

## 1.5.0 (6/20/23)
* Changed: Update updater.

## 1.4.0 (5/4/22)
* Fixed: Nested accordion toggle icons now display correctly.
* Fixed: Styles loading multiple times in some scenarios.
* Changed: Enqueue styles once in header instead of on-demand.

## 1.3.0 (4/4/22)
* Fixed: Block styling not loading in the editor in some scenarios.

## 1.2.0 (2/16/22)
* Added: Mai Accordion Item can now be set to load open by default.

## 1.1.0 (1/13/22)
* Added: Anchor field on accordion block.

## 1.0.0 (9/15/21)
* Added: New custom icons for accordion blocks.
* Changed: Major UI improvements. Adding a title and new accordion items are now much easier.
* Fixed: Accordion CSS was not enqueued when first adding a block to the editor in some instances.

## 0.3.1 (4/21/21)
* Changed: Update updater.

## 0.3.0 (2/13/21)
* Added: Mai logo icon to updater.

## 0.2.0 (2/13/21)
* Fixed: Marker caret still showing on Chrome/Safari (webkit).

## 0.1.0
Initial release.
