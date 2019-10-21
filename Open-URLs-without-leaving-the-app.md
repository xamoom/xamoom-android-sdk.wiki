Since SDK version 3.11.4 it is possible to open URLs with a given scheme in the [XamoomWebViewActivity](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/XamoomContentWebViewActivity.kt) without leaving the app. This Activity just opens the URL and do no styling or handling of the loaded content.

This URL handling logic only works for [LinkViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/ViewHolders/ContentBlock4ViewHolder.java) and [ImageViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/ViewHolders/ContentBlock3ViewHolder.java).

## Usage
For using this functionality you have to set the URL scheme parameter as ArrayList<String> and set this List when initializing the XamoomContentFragment.

```kotlin
val urls = arrayListOf("apple.com", "google.com")
val fragment = XamoomContentFragment.newInstance("API-KEY", urls)
```

Note: Like in this example, https://www.apple.com and https://developer.apple.com will be opened in the WebView because the URL contains "apple.com"

## http

Since SDK version 3.11.14, all urls starting with **http** will be replaced by **https** urls.