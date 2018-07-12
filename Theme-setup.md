**Themes based on the Genesis Framework are supported by default! No changes needed.**

*Please note that it is possible that there are some Genesis themes that can not be supported due to their structure.*

There are more themes with similar implementations like Genesis to insert code before and after the website HTML through actions hooks.  
[See a full list here with currently known themes](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/Compatible-theme-hooks)

For other themes there are two options.
* **[Simple theme setup:](#simple-theme-setup)** Just add two lines of code and use the frontend functionalities from this plugin
* **[Custom theme setup:](#custom-theme-setup)** Disable the frontend rendering of HTML by this plugins and make your theme compatible yourself like you want.

## Simple theme setup
First of all, I strongly advice to create a child theme if you didn't already! [Click here for more information](https://codex.wordpress.org/Child_Themes "Click here for more information").

Also, please check the list of [compatible theme hooks](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/Compatible-theme-hooks) since it's possible your theme already has compatible hooks to use.

If not, please read further:

Add this code directly after the &lt;body&gt; tag. This is probably located in the header.php or index.php theme file.
`<?php do_action('website_before'); ?>`

Add this code directly after the site content, before the wp_footer() function. This is probably located in the footer.php or index.php theme file.
`<?php do_action('website_after'); ?>`
*Important: This code needs to be a direct child of the &lt;body&gt; tag!*

The final output of your theme should be similar to this:
```PHP
<html>
	<head>
		/** HEADER CONTENT **/
	</head>
	<body>
		<?php do_action('website_before'); ?>
		<!-- WEBSITE CONTENT -->
		<?php do_action('website_after'); ?>
		<?php wp_footer(); ?>
	</body>
</html>
```

## Custom theme setup
*	Disable the front-end option in the settings page under the Appearances menu.
*	Scripts and styles will still be included!
*	[Click here for documentation on the Slidebars jQuery plugin](https://www.adchsm.com/slidebars/help/usage/).
*	[Click here for info on available actions and filters](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/Actions-&-Filters)
*	[Click here for info on available API functions](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/PHP-API)