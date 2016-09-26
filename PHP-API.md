* [Functions](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/PHP-API#functions)
* [Filters](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/Actions-&-Filters#filters)
* [Actions](https://github.com/JoryHogeveen/off-canvas-sidebars/wiki/Actions-&-Filters#actions)

## Functions

`the_ocs_off_canvas_sidebar();`

```
@since  0.3
@param  string|array|bool  $sidebars  (Optional) The ID of this sidebar as configured in: Appearances > Off-Canvas Sidebars > Sidebars
```

This will echo the sidebar with all content and necessary attributes. Though the plugin frontend feature does this normally (enabled by default), you can also do this yourself.

1. If you pass no variables it will echo all available off-canvas sidebars.  
**Example**: `the_ocs_off_canvas_sidebar();`

2. If you pass a string, it will look for the off-canvas sidebar with the same ID and echo that sidebar.  
**Example**: `the_ocs_off_canvas_sidebar( 'left' );`

3. If you pass an array of strings it will echo each off-canvas sidebar that matches with one of the passed strings.  
**Example**: `the_ocs_off_canvas_sidebar( array( 'left', 'right', 'top' ) );`

Your sidebar ID's can be found at **Appearances > Off-Canvas Sidebars > Sidebars**
