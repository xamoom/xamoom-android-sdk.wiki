Once you have implemented the Beacon logic and you successfully ranged your beacons, you are now ready for implementing Notifications. So the user will be noticed when the app is in background and a beacon is ranged. Here you will learn how to load a content with the related Beacon information and show the content data as a Notification. Also you will learn how to open a content when clicking on this Notification.

To show this Notifications read in [LocalBroadcastManager](https://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager), [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver) and Androids [Notification implementation guide](https://developer.android.com/training/notify-user/build-notification). 

## 1. Receiver Setup
First add a parameter for the IntentFilter action of the BroadcastReceiver. Also add a key for the IntentExtra of the Receivers Intent. The best place is in the companion object of your BeaconHelper class.

```kotlin
val FOUND_BEACON_RECEIVER = "found_beacons"
val BEACON_EXTRA = "beacon_extra"
```

## 2. Create a BroadcastReceiver
Now its time to implement your BroadcastReceiver. The best place for this will be your apps "main" application class.

```kotlin
private val mFoundBeaconsReceiver = object : BroadcastReceiver() {
   override fun onReceive(context: Context, intent: Intent) {
      val extras = intent.extras ?: return
      val beacons = extras.getParcelableArrayList<Beacon>(BeaconHelper.BEACON_EXTRA)
      
      if (beacons!!.size > 0) {
         val beacon = beacons[0]
      }
   }
}
```

In the **onReceive** function you will get the Beacons out of the Intent´s extra. 

## 3. Register the Receiver
After successfully BroadcastReceiver implementation you have to register it in the LocalBroadcastManager. This should be also be done in your "main" application. 

```kotlin
LocalBroadcastManager.getInstance(context).registerReceiver(mFoundBeaconsReceiver, IntentFilter(BeaconHelper.FOUND_BEACON_RECEIVER))
```
## 4. Send Broadcast
Now its time to send a broadcast when beacons are ranged. For this, implement a function in your BeaconHelper class, for sending a Broadcast.

```kotlin
/*
* Sends a broadcast with a broadcastId and beacons.
*
* @param broadcastId BroadcastId from XamoomBeaconService.
* @param beacons Beacons, if there should be beacons in the broadcast.
*/
private fun sendBroadcast(broadcastId: String, beacons: ArrayList<Beacon>?) {
   val intent = Intent(broadcastId)
   
   if (beacons != null) {
      intent.putParcelableArrayListExtra(BEACON_EXTRA, beacons)
   }

   LocalBroadcastManager.getInstance(context).sendBroadcast(intent)
}
```

**Note:** Its very important to use the same key for the Intent´s extra, as earlier used in the BroadcastReceiver. Otherwise your Receiver will not get any Beacon. 

After setting up this method you have to call it in the **didRangeBeaconsInRegion** function.

```kotlin
sendBroadcast(FOUND_BEACON_RECEIVER, rangedBeacons)
``` 

## 5. Load content for Beacon
After sending the Broadcast you have to expand your BroadcastReceivers onReceive function. Here you have to add the **getContentByBeacon** function of the EnduserApi to load the related content.

```kotlin
enduserApi.getContentByBeacon(100, beacon.id3.toInt(), null, null, ContentReason.NOTIFICATION, object : APICallback<Content, List<Error>> {
   override fun finished(result: Content?) {
      if (result != null) {
         val title = result.title
         val text = result.description
         val id = result.id

         // Show notification logic here
      }
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

## 6. Show Notification
After successfully load the related content you have to implement Android´s NotificationCenter logic for your own. The only adjustment you have to do is, to add an intent which have the loaded contentId as extra parameter. Add this Intent as PendingIntent of your Notification. The extras key should be defined in the Activity you want to handle the incoming intent later.

```kotlin
val activityIntent = Intent(context, YourActivity::class.java)
activityIntent.flags = Intent.FLAG_ACTIVITY_NEW_TASK

if (contentId != null) {
   activityIntent.putExtra(YourActivity.EXTRA_CONTENT_NOTIFICATION_ID, contentId)
}

val pendingIntent = PendingIntent.getActivity(context, 0, activityIntent, 0)
```

## 7. Notification interaction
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
