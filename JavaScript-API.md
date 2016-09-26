* [Properties](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/JavaScript-API#properties)
* [Methods](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/JavaScript-API#methods)
* [Hooks](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/JavaScript-API#hooks)

## Object

Global Off-Canvas Sidebars object: `ocsOffCanvasSidebars`

## Properties

`site_close` (boolean)  
This will close the sidebar when clicking on the main website (`true` by default)

`disable_over` (numeric / pixels)  
This will disable the off-canvas sidebars when the window width is above the set pixels

`hide_control_classes` (boolean)  
This will hide the off-canvas sidebars control elements by their classes when the window width is above the value set in `disable_over`

`scroll_lock` (boolean)  
This will disable scrolling in the main website when a off-canvas sidebar is active

`sidebars` (array)  
The off-canvas sidebars and their settings

`slidebarsController` (object)  
The Slidebars instance

`useAttributeSettings`  (boolean)  
This will use the attributes as settings instead of this objects settings

`_touchmove` (boolean)  
Used to prevent an actual swipe event to behave like a click. (bug in some browsers)  
If set to `true` the user is swiping

***

## Methods:

`setupTriggers` (overwritable)  
Setup all default triggers (default functionality from the plugin)

`setSidebarDefaultSettings` (overwritable)
Set the default settings for sidebars (by default only if they are not found)

`_getSetting` (internal function, do not overwrite)  
Get the global setting or the sidebar setting (if set to overwrite)

`_checkDisableOver` (internal function, do not overwrite)  
Validate the disable_over setting ( using `_getSetting()` )

***

## Hooks

`ocsBeforeInitHook();` & `ocsAfterInitHook();`  
Function call before and/or after initializing.  
These functions will be called automatically when they are defined as functions in your scripts

**Example 1:**  
```js
function ocsBeforeInitHook() {
	/**
	 * Change the site_close setting
	 * This will close the sidebar when clicking on the main website
	 * (This is true by default)
	 */
	ocsOffCanvasSidebars.site_close = true;

	/**
	 * Change the disable_over setting
	 * This will disable the off-canvas sidebars when the window width is above 1000 pixels
	 */
	ocsOffCanvasSidebars.disable_over = 1000;

	/**
	 * Change the hide_control_classes setting
	 * This will hide the off-canvas sidebars control classes when the window width is 
	 * above pixels set in disable_over
	 */
	ocsOffCanvasSidebars.hide_control_classes = true;

	/**
	 * Change the scroll_lock setting
	 * This will disable scrolling in the main website when a off-canvas sidebar is active
	 */
	ocsOffCanvasSidebars.scroll_lock = true;
}
```

**Example 2:**  
```js
function ocsAfterInitHook() {
	/**
	 * Change the whole setup to be as your own liking
	 * The setupTriggers function is called by default
	 * This is a slightly modified fragment of code from the default frontend JS of this plugin
	 */
	ocsOffCanvasSidebars.setupTriggers = function() {
		var controller = ocsOffCanvasSidebars.slidebarsController;
		var id = 'left';

		jQuery( document ).on( 'touchend click', '.ocs-toggle-' + id, function( e ) {
			// Stop default action and bubbling
			e.stopPropagation();
			e.preventDefault();

			// Prevent touch+swipe
			if ( true === ocsOffCanvasSidebars._touchmove ) {
				return;
			}
			// Toggle the slidebar with respect for the disable_over setting
			if ( ocsOffCanvasSidebars._checkDisableOver( 'ocs-' + id ) ) {
				controller.toggle( 'ocs-' + id );
			}
		} );
	};
}
```