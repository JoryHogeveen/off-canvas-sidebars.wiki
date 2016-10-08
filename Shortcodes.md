### `[ocs_trigger]` | `[ocs_trigger]Content[/ocs_trigger]`

This can be a simple shortcode or a nested shortcode.

**Arguments:**
```
id       (Required) The off-canvas sidebar ID.
action   The trigger action. (toggle, open or close)   Default: toggle
element  The HTML element.                             Default: button
button   Add a button class? 0 = no, 1 = yes.          Default: 0
text     The text to show. (supports HTML)             Default: ''
attr     List of other attributes to add               Format:  key : value ; key : value
```
_Note: You can also use `attributes` instead of `attr` for readability. (if both are used, `attributes` is ignored)_

**Example 1**: Simple shortcode with basic options:  
```
[ocs_trigger id="left" text="Click here!"]
```

**Example 1**: Simple shortcode with all options:  
```
[ocs_trigger id="left" action="open" element="a" button="1" text="My trigger button!" attr="href: #; rel: nofollow; alt: Yay!!"]
```

**Example 2**: Nested shortcode with some options:  
```
[ocs_trigger id="right" attr="type:button;alt:Yay!!"]My trigger button text[/ocs_trigger]
```

**Example 3**: Nested shortcode around an image:
```
[ocs_trigger id="left" action="toggle" element="span"]<img src="http://yourdomain/etc" />[/ocs_trigger]
```

**Example 4**: Simple shortcode with image output:
```
[ocs_trigger id="left" element="img" attr="src:http://yourdomain/etc"]
```