=== Smart Image Upload Resizer ===
Contributors: ivanusto
Tags: image, resize, upload, webp, avif
Requires at least: 5.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.4.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A lightweight WordPress plugin that automatically resizes uploaded images, supports WebP and AVIF conversion, and optimizes website loading speed.

== Description ==
Smart Image Upload Resizer is a simple yet powerful WordPress plugin that automatically adjusts image dimensions and quality during upload, with support for WebP and AVIF formats through WordPress's official advanced image format support plugin. It helps optimize your website's image resources.

= Key Features =
* Automatically reduces uploaded image dimensions
* Customizable maximum width and height (up to 2560 pixels)
* Adjustable image quality (compression rate)
* Supports JPEG, PNG, GIF, WebP, and AVIF formats
* Preserves PNG and GIF transparency during resize
* Compatible with WordPress's official advanced image format support plugin
* Automatically maintains image aspect ratio
* Optimized memory management for low-spec cloud hosting environments

= How to Use =
1. Install and activate the plugin through the WordPress plugins page
2. Go to "Settings" > "Smart Image Upload Resizer Settings"
3. Configure your desired maximum width, height, and image quality
4. Start uploading images, the plugin will process them automatically

= Ideal Use Cases =
* Websites needing to limit uploaded image sizes
* Storage space optimization
* Website loading speed optimization
* Websites requiring unified image dimension management

This plugin's functionality is also integrated into Omni Webmaster & SEO Suite, an all-in-one webmaster toolkit by the same author available on WordPress.org: https://wordpress.org/plugins/omni-webmaster-seo-suite/. Do not run both at once; the suite automatically yields to this standalone plugin to avoid resizing images twice.

== Installation ==
1. Download and install "Smart Image Upload Resizer" from the WordPress plugin directory
2. Or upload the zip file via WordPress admin panel
3. Activate the plugin
4. Go to "Settings" > "Image Resizer Settings" to configure

== Frequently Asked Questions ==
= Will this plugin affect already uploaded images? =
No. The plugin only processes new images uploaded after activation.

= What image formats are supported? =
JPEG, PNG, GIF, WebP, and AVIF formats are supported. (AVIF requires PHP 8.1+)

= What's the maximum supported image size? =
For stability on older cloud hosting specifications, the maximum supported dimension is 2560 pixels.

= How's the image quality after adjustment? =
You can customize image quality (1-100%) in settings, default is 80%. This value typically provides a good balance between file size and visual quality. For better visual quality, you can increase it to 85.

= Does the plugin require any PHP extensions? =
Yes, the PHP GD extension is required. The plugin will notify you and deactivate automatically if GD is not available at activation time. If GD disappears later (e.g. after a PHP version change), resizing is safely skipped and uploads proceed with the original images.

= What happens if resizing fails? =
Since 1.3.0, any failure (unreadable image, missing GD function, save error) lets the upload proceed with the original, untouched image instead of blocking the upload with an error.

== Screenshots ==
1. Plugin settings page
2. Image upload effect demonstration

== Changelog ==
= 1.4.1 =
* Tested against WordPress 7.2. In 7.2 the media library grid, the Add New Media File page and every media modal use the client-side pipeline when it is enabled. With GD available the plugin still turns it off, so uploads from all of them are resized to the configured bounds on the server.
* The release package no longer contains the `.gitattributes` file.

= 1.4.0 =
* Fixed: WordPress 7.1 silently voided the configured maximum dimensions. Its client-side media processing scales the image in the browser and posts the result back, so the server-side resize this plugin performs was either discarded (the browser's own 2560px copy replaced the main file) or rejected outright, because core validates an `original` sideload against the stored dimensions and returns a 400 once they no longer match. While GD is available the plugin now keeps the pipeline server-side through the `wp_client_side_media_processing_enabled` filter, which is where the configured bounds are actually enforced. Without GD the plugin is a no-op, so the browser pipeline is left alone.
* Fixed: sub-sizes posted back to `/wp/v2/media/{id}/sideload` were run through the resize step a second time. They reach the same upload prefilter as a normal upload but were already sized by the browser. Sideloads, and media created with `generate_sub_sizes=false`, are now left untouched, a safety net for the case where another plugin forces client-side processing back on.
* Tested against WordPress 7.1.

= 1.3.0 =
* Improvement: Fail-safe uploads: if any resize step fails, the original image is now uploaded unchanged instead of the whole upload being aborted with an error.
* Improvement: Runtime GD check: if the GD extension disappears after activation (e.g. PHP version change), resizing is skipped safely instead of causing a fatal error on upload; a notice is shown on the settings page.
* Internationalization: All user-facing strings are now translatable (English base) with a bundled Traditional Chinese (zh_TW) translation in /languages.
* Cleanup: Fixed invalid plugin header fields (removed non-standard "Plugin Name (EN)", English description, added Requires at least / Requires PHP, Plugin URI now points to the GitHub repository).
* Cleanup: Updated license metadata in readme.txt to GPLv2 or later to match the plugin header and bundled LICENSE.

= 1.2.0 =
* Feature: Added support for AVIF image format (requires PHP 8.1+ and GD AVIF support)
* Fix: Prevent upload failure when uploading unsupported image types (e.g., SVG, ICO) by ignoring them instead of throwing an error
* Improvement: Added `function_exists` checks for WebP and AVIF to prevent fatal errors on servers without support

= 1.1.0 =
* Fix: Preserve PNG and GIF transparency during image resize
* Fix: Ensure GD resources are always freed even when an error occurs (memory leak fix)
* Security: Added sanitize_callback to validate and clamp settings values on save
* Security: Added capability check in options page
* Security: Use esc_url() for settings link URL
* Improvement: HTML min/max attributes on settings inputs to match server-side constraints
* Improvement: GD extension check on plugin activation with a clear error message
* Improvement: Render functions now use cached options instead of extra DB queries
* Improvement: Settings link placed first in the plugin action links list

= 1.0.0 =
* Initial release

== Upgrade Notice ==
= 1.3.0 =
Fail-safe uploads (failures no longer abort the upload), runtime GD guard against fatal errors, and full internationalization with bundled zh_TW translation. Recommended update for all users.

= 1.2.0 =
This version adds AVIF support and fixes a critical bug where uploading unsupported formats like SVG caused the upload to fail completely. Recommended update.

= 1.1.0 =
This version fixes PNG/GIF transparency preservation, patches a memory leak, and adds settings sanitization. Recommended update for all users.

= 1.0.0 =
This version adds WebP support and improves memory usage efficiency. Recommended update for all users.

== Additional Info ==
* For optimal performance, it's recommended to configure appropriate settings before uploading images
* If your website uses caching plugins, you may need to clear the cache after changing settings
