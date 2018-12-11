## Make your first call

Grab a contentId from your [xamoom-system](https://xamoom.net/) (open a page and copy id from url) and make your first call like this:

```kotlin
EnduserApi("your-api-key", applicationContext).getContent("", object : APICallback<Content, List<Error>> {
   override fun finished(result: Content) {
      Log.v(TAG,"Content: " + result)
   }

   override fun error(error: List<Error>) {
   }
})
```

## Show your content

Use the XamoomContentFragment to show your content.

```kotlin
val fragment = XamoomContentFragment.newInstance("YOUTUBE-API-KEY")
fragment.enduserApi = enduserApi
fragment.setContent(content, false, false)
childFragmentManager.beginTransaction()
                    .replace(R.id.main_frame_layout, fragment)
                    .commit()
```

## Beacons

To monitor and range beacons use the [Android-Beacon-Library](https://github.com/AltBeacon/android-beacon-library).
Then get your connected content with:
```java
EnduserApi("", applicationContext).getContentByBeacon(MAJOR, MINOR, object : APICallback<Content, List<Error>> {
                override fun finished(result: Content) {
                    Log.v(TAG, "Content: " + result;)
                }

                override fun error(error: List<Error>) {
                    
                }
            })
```

## Offline

### Save & get entities offline

You can save your entities offline and use them even if you are not connected
to the internet.

To save entities offline use `OfflineStorageManager` methods for saving.
For example to save a content works like this:

```kotlin
val manager = OfflineStorageManager.getInstance(applicationContext)
            try {
                manager.saveContent(content, false, object: DownloadManager.OnDownloadManagerCompleted() {
                    override fun completed(urlString: String?) {
                        Log.v(TAG, "Content image saved: " + urlString);
                    }

                    override fun failed(urlString: String?, downloadError: DownloadError?) {
                        Log.v(TAG, "Failed saving: " + urlString);
                    }
                })
            } catch (e: MalformedURLException) {
                e.printStackTrace()
            }
```

To get offline saved entities use the `EnduserApi` and set the offline property
to true:
```kotlin
enduserApi.isOffline = true;
```
All `EnduserApi` calls will now return you the offline saved entities.

### Push Notification

To use our Push Notifications please check our [Push Notification Documentation](https://github.com/xamoom/xamoom-android-sdk/wiki/Push-Notification-Kotlin).