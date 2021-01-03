Pointers:
* _aapt_ tool creates a R class.
* R class has all resource references: 
   * _R.id.id_name_
   * _R.layout.file_name_ 
   * _R.drawable.images_
* `values` folder under `res` contains _strings.xml_.
* We can define string values in _strings.xml_ and reference then using 
    * @string/resource_name in xml.
    * R.string.resource_name in java.
* We can group styles and reuse them, it reduces repetition.
   * styles.xml file in res->values can contain this.
   * Reference [link](https://developer.android.com/guide/topics/ui/look-and-feel/themes)

* Theme is activity specific but a style is view specific.
* PS. An activity contains multiple views.
