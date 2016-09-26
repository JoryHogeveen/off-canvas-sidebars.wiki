## Filters

`ocs_website_before_hook` & `ocs_website_after_hook`
Change the before and after hooks with filters. This will disable the option on the settings page.
Both have only one parameter (string).

## Actions

`ocs_custom_content_sidebar_before` & `ocs_custom_content_sidebar_after`
Add content before or after an off canvas sidebar

* **@since** 0.3
* **@see** OCS_Off_Canvas_Sidebars->default_sidebar_settings for the sidebar settings
* **@param**  string  $sidebar_id    The ID of this sidebar as configured in: Appearances > Off-Canvas Sidebars > Sidebars
* **@param**  array   $sidebar_data  The sidebar settings