Pointers:
* To check memory usage using memory profiler under android profiler, check the [link](https://developer.android.com/studio/profile/memory-profiler) for details.
* In case of large list in scroll view, we don't to load the complete list, its a wastage of memory.
* We load and reuse view groups that are visible in screen, we don't load images that are not visible to screen.
* use it for large lists only, no need to use it when list size is less.

