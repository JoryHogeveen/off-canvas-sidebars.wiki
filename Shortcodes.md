### `[ocs_trigger]` | `[ocs_trigger]Content[/ocs_trigger]`

This can be a simple shortcode or a nested shortcode.

**Arguments:**
```
id       (Required) The off-canvas sidebar ID.
action   The trigger action.                    **Default**: toggle
element  The HTML element.                      Default: button
button   Add a button class? 0 = no, 1 = yes.   Default: 0
text     The text to show.                      Default: ''
attr     List of other attributes to add        Format:  key : value ; key : value
```

1. Example 1 (simple shortcode with all options):  
```
[ocs_trigger id="left" action="open" element="a" button="1" text="My trigger button!" attr="href: #; rel: nofollow; alt: Yay!!"]
```

2. Example 2 (nested shortcode with some options):  
```
[ocs_trigger id="right" attr="type:button;alt:Yay!!"]My trigger button text[/ocs_trigger]
```