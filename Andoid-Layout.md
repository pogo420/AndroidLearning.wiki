Pointers:
* Activity is superset and layout is the subset.
* We define the actual position of app objects in layout.
* Layout objects cheat [sheet](https://drive.google.com/file/d/1ir6fSePt7FI4XA4_CIQ8KZFkE6rCORrR/view?usp=sharing).
* We define the layout using
    * ` xml` during compile time.
    * Java programs in runtime.
* We set the content layout xml in `onCreate()` method, Using `setContentView(R.layout.userinput_test);`
* `db` 
   * dp is density independent pixel is unit of measure of shapes.
   * It enables same physical size irrespective of device size.
   * Touch targets must be at least 48 dbs tall and wide.

* AndroidManifest:
  * Has high level attributes like project theme and SDK levels.
  * Activity attributes like labels, theme, etc.
   
* TextView:
   * `layout_width` and `layout_height` can be set to `wrap_content`, which implies dynamic fit with change in text length.
   * For fonts we use unit called `sp` or scale independent pixel.

* ImageView:
   * For image fields.  
   * Image should be in drawable directory.
   * centreCrop is good scale type for images. Its for edge to edge look, full bleed images.

* ViewGroups:
   * They contain children views.
   * Define app screen or UI.
   * Also called parent view.
   * Types: 
       * Linear Layout: As vertical column or horizontal rows
       * Relative Layout: Position views relative to parent or relative to children.
   * LayoutWeight -> Helps to spread views with a proportion. Perfect for changing screen size.
   * Relative Layout:
      * Relative to parent: play with boolean _alignParentTop, alignParentBottom, alignParentRight, alignParentLeft_.
      * By default above parameters are false.
      * Relative to sibling is also possible, we define sibling position based on the id of view.
   * Padding and Margin:
      * Padding is handled by the view on which we are applying.
      * Margin is handled by the parent of the view on which we are applying.
   * Overlapping Views:
      * Sequence of views in layout xml is important.
      * Views are drawn in screen based on the sequence of views in layout xml
       
* **OnClick** event is available for all Views.
