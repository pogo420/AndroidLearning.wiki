Pointers:

* Screen density is # of pixels in a screen.
* Its usually refers as dots per inch(dpi).
* There are 5 density buckets.

|bucket name|dpi approx| 1 dp equivalent|
|---|---|---|
|mdpi or medium| 160dpi|1 px|
|hdpi or high| 240dpi|1.5 px|
|xhdpi or extra high| 320dpi|2 px|
|xxhdpi| 480dpi|3 px|
|xxxhdpi| 640dpi|4 px|

* Providing different sizes helps in avoiding blurry, distorted images. 
* It also helps in reducing compute on image processing.
* For best performance we need to give multiple version of an image in different folders keeping name same.
* folder example: drawable-hdpi 
* We need to reference like `R.drawable.image_name`. **Android will select appropriate size for us.** 
* As all version of image has same name(different folder), we only name it in code and rest is done by Android.
