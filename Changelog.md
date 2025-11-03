## [0.5.9](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.9)

*	**Enhancement:** Refactor settings import to use textarea input.
*	**Fix:** Only trigger import/export tab handlers on init.
*	**Security:** Proper import nonce validation.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/123)

## [0.5.8.5](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.8.5)

*	**Hotfix:** Security fix (administrators only).

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/122)

## ~0.5.8.3~ > [0.5.8.4](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.8.4)

*	**Hotfix:** Security fix (registered users with edit capabilities only).

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/121)

## [0.5.8.2](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.8.2)

*	**Hotfix:** Security fix (contributor+ users only).

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/119)

## [0.5.8.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.8.1)

*	**Fix:** Incomplete merge of JS code.
*	**Enhancement:** Link close option is now opt-in.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/117)

## [0.5.8](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.8)

*	**New:** Filter `ocs_enable_frontend`, modify enable frontend setting.
*	**New:** Filter `ocs_enable_assets`, can be used to disable frontend assets. [#114](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/114)
*	**New:** Filter `ocs_inline_styles`, modify the plugin inline styles.
*	**Enhancement:** Improve init handler for frontend.
*	**Enhancement:** Changed the default hooks for easier onboarding as the WP core hooks are now supported by most themes.
*	**Enhancement:** Improve adding inline styles.
*	**Enhancement:** Add `rel="nofollow"` XFN attribute to link type element triggers. [#116](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/116)
*	**Fix:** JS multiple events as string param.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/111)

## [0.5.7.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.7.1)

*	**Fix:** Class concatenation bug. [#104](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/104) (Props: [Samuele Mancuso](https://github.com/AllWorkNoPlay-95))

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/108)

## [0.5.7](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.7)

*	**Enhancement:** Improved compatibility with the toolbar and fixed elements (legacy CSS mode).
*	**Enhancement:** Update to data attributes.
*	**Enhancement:** New filter `ocs_sidebar_attributes`.
*	**Enhancement:** New filter `ocs_sidebar_element`.
*	**Enhancement:** Added event action manager.
*	**Enhancement:** Do not add the same triggers again on reinit.
*	**Enhancement:** Load widget admin assets in site head instead of each widget separately.
*	**UI** Use WP meta box functions for setting pages to enhance UI compatibility.
*	**Fix:** Set slidebars script to plugin version to prevent browser cache issues.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/99)

## [0.5.6](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.6)

*	**Feature:** Overwrite hook priority within the plugin settings.
*	**Feature:** Basic theme hook setup validator. [#95](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/95)
*	**Enhancement:** Reorder settings page fields.
*	**Enhancement:** Improve Slidebars init and allow reinit.
*	**Enhancement:** Added `ocs_default_settings` and `ocs_default_sidebar_settings` filters.
*	**Fix:** Make sure sidebars correctly overwrite global settings. [#91](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/91)
*	**Fix:** Escape all translated strings for HTML.
*	**Fix:** Add `rel="noopener noreferrer"` to all links that open in a new tab.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/92)

## [0.5.5](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.5)

*	**Compatibility**: Changed the CSS to be compatible with `position: sticky;` elements. [#83](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/83)
*	**Compatibility**: Fix default before and after widget args. Widget element changed to `<div>` instead of `<li>`. [#88](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/88)
*	**Enhancement**: Late init option. [#81](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/81)
*	**Enhancement**: Allow minimum value of 0 for numeric settings.
*	**Fix**: Gutenberg notice that OCS couldn't be initialized.
*	**UI**: Rename control elements to triggers (uniform names).

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/84)

## [0.5.4](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.4)

*	**Compatibility:** Support `wp_body_open` as `website_before` hook introduced in WordPress 5.2. [#70](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/70)
*	**Enhancement:** Allow Genesis Framework hooks to be overwritten in respect for `wp_body_open`.
*	**Enhancement:** Use CSS `vh` unit for canvas container min-height instead of JavaScript.
*	**Enhancement:** Better use of WP core UI elements.
*	**Enhancement:** Code quality improvements.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/71)

## [0.5.3](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.3)

*	**Enhancement:** Don't render triggers of disabled sidebars if auto-hide is enabled. [#56](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/56)
*	**Enhancement:** Support `wp_footer` as `website_after` hook. (Not compatible with all themes!)
*	**Enhancement:** Filters to overwrite `website_before` and `website_after` hook priorities.
*	**Enhancement:** Do not render inactive trigger buttons if auto-hide is enabled.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/58)

## [0.5.2](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.2)

*	**Feature:** New filter: `ocs_is_sidebar_enabled` to filter whether a sidebar should be rendered or not.
*	**Enhancement/Refactoring:** Class autoloader.

## [0.5.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5.1)

*	**Fix:** Bug with creating sidebars on a new installation. [#52](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/52)
*	**Enhancement/Refactoring:** Control trigger rendering.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/53)

## [0.5](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.5)

*	**Feature:** Make closing the slidebar after clicking a link an option. [#47](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/47) & [#48](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/48)
*	**Feature:** Add icon options in control trigger API and shortcode.
*	**Feature:** Enhance widget UI with advanced options for control triggers. [#27](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/27)
*	**Enhancement:** Setting page JS and UI enhancements.
*	**Enhancement:** Use data attributes to conform [W3C HTML5 specifications](http://www.w3.org/TR/html5/dom.html#embedding-custom-non-visible-data-with-the-data-*-attributes). [#50](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/50) 
*	**Enhancement:** Add support links on plugins overview page.
*	**Refactoring:** Separate classes for tabs, page and settings/validation. Enhances plugin option validation. [#38](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/38)
*	**Refactoring:** Global OCS_DOMAIN constant.
*	**Updated/Added:** Screenshots.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/36)

## [0.4.2](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.4.2)

*	**Enhancement:** Keep scrollbar visible when scroll lock is active. [#44](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/44) & [PR #45](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/45) 
*	**Enhancement:** (Slidebars library) Make sure that percentage based widths are rounded to actual pixels to prevent 1px differences on display.
*	**Fix:** PHP Notice on `fixed_elements` key.
*	**Compatibility:** Tested with WordPress 4.9

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/43)

## [0.4.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.4.1)

*	**Fix:** Loading the correct menu in an off-canvas sidebar was not working correctly. [#37](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/37)
*	**Fix:** Scroll lock feature with CSS instead of JavaScript. [#39](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/39)
*	**Enhancement:** Add active sidebar ID to the html element classes. [#41](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/41)

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/40)

## [0.4](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.4)

*	**Feature:** `[ocs_trigger]` shortcode to display trigger buttons/elements anywhere you like, [click here for documentation](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/Shortcodes). [#24](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/24)
	*	Shortcode generator available in the settings page.
	*	Integrate a shortcode generator with the WP Editor. [#32](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/32)
*	**Enhancement:** New "Legacy CSS" mode. Modified the Slidebars library to support older CSS2 animations. Can fix a lot of issues with fixed elements. [#26](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/26)
*	**Compatibility:** Modified the default Slidebars CSS to support anchor links and common smooth scroll implementations.
*	**Compatibility:** Some enhancements for compatibility with the WP Admin Bar.
*	**UI:** Improve widget UI [#27](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/27)
*	**Fix:** Enhance the codebase to be more aligned with the WP coding standards with CodeClimate.

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/25)

## [0.3.1.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.3.1.1)

*	**Fix:** Settings page checkbox bug when saving

## [0.3.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.3.1)

*	**Feature:** Allow changing this plugin capability to show the settings page
*	**Fix:** Update fixed element compat for the new Slidebars version (still experimental, Slidebars still doesn't fully support fixed elements within the site container)
*	**Fix:** Don't echo empty sidebar CSS selectors if no styles are set
*	**UI:** Set `.ocs-button` to `cursor: pointer;` by default
*	Update textdomain hook

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/23)

## [0.3](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.3)

*	**Feature:** Allow sidebars to overwrite some general settings
*	**Feature:** Option to set padding to sidebars
*	**Feature:** Option to choose other content types than only a WP sidebar for an off-canvas sidebar
*	**Feature:** Option to set your own CSS prefix (some classes are fixes to `ocs` and can't be changed, the prefix `ocs` is also the default prefix for new installations)
*	**Feature:** Added various actions, filters and JS hooks - [Click here for info](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki)
*	**Feature:** OCS API functions to output off canvas sidebars in your theme instead of using this plugin frontend functions - [Click here for info](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/PHP-API)
*	**Fix:** Sidebar ID validation wasn't correct

Detailed info: [PR on GitHub](https://github.com/JoryHogeveen/off-canvas-sidebars/pull/10)

## [0.2.2](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.2.2)

*	**Feature:** Option to set the animation speed for sidebars
*	**Feature:** Option to use the FastClick library - [Click here for info](https://github.com/JoryHogeveen/off-canvas-sidebars/issues/9 "Click here for info")
*	**Fix:** Disabling sidebars on global settings page didn't work

## [0.2.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.2.1)

*	**Fix:** Add touch events for iOS mobile device compatibility
*	**Enhancement:** Added some actions for front-end (see Other Notes)

## [0.2.0.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.2.0.1)

*	**Fix:** Global variable bug
*	**UI:** Improve settings page

## [0.2](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.2)

*	Update Slidebars plugin to v2.0.2: [click here for info](https://www.adchsm.com/slidebars/features/ "Slidebars Features")
*	**Feature:** An unlimited amount of off-canvas sidebars (No longer just one left, one right)
*	**Feature:** 2 new locations (top and bottom)
*	**Feature:** 2 new effects (reveal and shift)
*	**UI:** Improved settings pages
*	**I18n:** Translations are now managed at [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/off-canvas-sidebars "translate.wordpress.org")
*	Screenshots updated
*	Tested with WordPress 4.6

## [0.1.2](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.1.2)

*	**Feature:** First experiment for compatibility with fixed elements within the site container with the use of `transform: translateZ` (needed for `-webkit-` and `-moz-` only). [See problem here](http://stackoverflow.com/questions/2637058/positions-fixed-doesnt-work-when-using-webkit-transform "See problem here")
*	**Improvement:** Usage of a single instance of the class

## [0.1.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.1.1)

*	**Feature:** Added the option to change the website_before and website_after hook names

## [0.1](https://github.com/JoryHogeveen/off-canvas-sidebars/releases/tag/0.1)

Created from nothingness just to be one of the cool kids. Yay!