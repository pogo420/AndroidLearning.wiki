Pointers:
* To check memory usage using memory profiler under android profiler, check the [link](https://developer.android.com/studio/profile/memory-profiler) for details.
* In case of large list in scroll view, we don't to load the complete list, its a wastage of memory.
* We load and reuse view groups that are visible in screen, we don't load images that are not visible to screen.
* use it for large lists only, no need to use it when list size is less.
* For smaller list of items, create a list view and add items in incremental fashion.
* `ArrayAdapter` class only supports TextView as items by default. 
* To use it for custom views, we need to create custom ArrayAdapter class.
* Following steps are needed:
   * Create a `ListView` layout, it will be the parent to add views.(L1)
   * Create layout for items(Assuming same for all items).(L2)
   * Create a class and extent `ArrayAdapter` class.
   * In the constructor of super(`ArrayAdapter`): send the context and List of items to show(`ArrayList`).
   * `getView()` method of custom adapter is called for every items to show  that view in screen.
   * Inside `getView()` we inflate the view with L2 if view is not reused(newly created).
   * Position info and item view of ListView will be send to getView(). Use that info to set the item view(L2) with data.'
   * In Custom `ArrayAdapter` only view of item is used as referenced.
   * In the parent list view(L1) add the adapter.
   * Check the code [examples](https://github.com/pogo420/AndroidLearning/blob/main/app/src/main/java/com/example/androidlearning/WordsAdapter.java) for details.
