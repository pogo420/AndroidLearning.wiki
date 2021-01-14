Pointers:

![](https://developer.android.com/guide/components/images/activity_lifecycle.png)

* Activity defines the user interface.
* There are events associated with app usage, when interacts with activity.
* We can override these events(class: `AppCompatActivity`).
* When an app is opened
   * onCreate() 
   * onStart()
   * onResume()
* When an app is closed
   * onPause()
   * onStop()
   * onDestroy()
* When app goes to background
   * onPause()
   * onStop()
* When app comes from background to foreground
   * onRestart()
   * onStart()
   * onResume()

* details:
   * create --> When activity is created.
   * resume --> When activity is visible + user can interact.
   * pause  --> When activity is visible + user can not interact.
   * stop --> When activity is hidden.
   * destroy --> When activity is destroyed.