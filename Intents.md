Pointers:
* Delegating activity to another app/ app component.
* In intent there are four important components:
   * Action. 
   * Data to act on.
   * context.
   * component.
* There are two types of intent:
   * implicit: We **don't know** which app component can handle the request. 
   * explicit: We **know** which app component can handle the request. 
* Implicit intent:
   * Do not explicitly specify the app that will handle the action and data. 
   * OS determines the application that can process the action with data.
   * Intent [documentation](https://developer.android.com/guide/components/intents-common).
* Explicit intent:
   * Never use a explicit intent to open 3rd party app.
   * For explicit intent we send data, context and component(class/ activity that will handle).
   * 