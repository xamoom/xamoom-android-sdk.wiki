Once you have implemented the Beacon logic and you successfully ranged your beacons, you are now ready for implementing Notifications. So the user will be noticed when the app is in background and a beacon is ranged. Here you will learn how to load a content with the related Beacon information and show the content data as a Notification. Also you will learn how to open a content when clicking on this Notification.

To show this Notifications read in [LocalBroadcastManager](https://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager), [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver) and Androids [Notification implementation guide](https://developer.android.com/training/notify-user/build-notification). 

## 1. Create a BroadcastReceiver
The best place to show a Notification, is after rangeing a beacon successfully. As described in [Beacons](https://github.com/xamoom/xamoom-android-sdk/wiki/Beacons) you can use the "mFoundBeaconReceiver" to show a Notification.

```kotlin 
LocalBroadcastManager.getInstance(mContext).registerReceiver(mFoundBeaconsReceiver,
                IntentFilter(XamoomBeaconService.FOUND_BEACON_BROADCAST))

private val mFoundBeaconsReceiver = object : BroadcastReceiver() {
   override fun onReceive(context: Context, intent: Intent) {
      if (intent.extras != null) {
         val beacons = intent.extras!!.getParcelableArrayList<Beacon>(XamoomBeaconService.BEACONS)
         val contents = intent.extras!!.getParcelableArrayList<Content>(XamoomBeaconService.CONTENTS)

         // Notification logic here.
      }
   }
}
```

## 2. Show Notification
Now you have to implement Android´s NotificationCenter logic for your own. The only adjustment you have to do, is to add an intent which have the loaded contentId as extra parameter. Add this Intent as PendingIntent of your Notification. The extras key should be defined in the Activity you want to handle the incoming intent later.

```kotlin
val activityIntent = Intent(context, YourActivity::class.java)
activityIntent.flags = Intent.FLAG_ACTIVITY_NEW_TASK

if (contentId != null) {
   activityIntent.putExtra(YourActivity.EXTRA_CONTENT_NOTIFICATION_ID, contentId)
}

val pendingIntent = PendingIntent.getActivity(context, 0, activityIntent, 0)
```

## 3. Notification interaction
To handle the Notifications Intent you have to check for an intent in your related activity. In the Activity **onCreate** function add the following code part.

```kotlin
if (intent != null) {
   val extras = intent.extras ?: return
   val contentId = extras.getString(EXTRA_CONTENT_NOTIFICATION_ID) ?: return
      
   enduserApi.getContent(contentId, object : APICallback<Content, List<Error>> {
      override fun finished(result: Content?) {
         val content = result ?: return
         print("Content: ${content.title}")
      }

      override fun error(error: List<Error>?) {
         val errorList = error ?: return
         print("Error: ${errorList[0]}")
      }
    })
}
```

When you successfully load a content you are able to show the content as described in our [Show page](https://github.com/xamoom/xamoom-android-sdk/wiki/Show-pages) guide.