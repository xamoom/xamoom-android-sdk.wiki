In this topic you will learn how to handle Push Notification, register a device for GeoPush and how to handle GeoPush.

With our push notification service you can either send a notification to every user, or just a selected group of users who are in a certain radius around a point.
To handle them in your app, you have to use our PushService, PushTokenListener and GeofenceBroadcastReceiver classes. With this classes you have not to implement all FCM service classes for your own, you just have to create your google-service.json file and register your app. For this follow the [Fire Base Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/android/client) instructions.

## Implementation

This three classes will handle all of your FCM logic. PushService will handle the received message, PushTokenListener handles the FCM token refresh and GeofenceBroadcastReceiver handles the user location updates for you. You only have to implement following lines to your Manifest.

```html
<service
   android:name="com.xamoom.android.xamoomsdk.Helpers.PushTokenListener">
   <intent-filter>
      <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
   </intent-filter>
</service>

<service
   android:name="com.xamoom.android.xamoomsdk.Helpers.PushService">
   <intent-filter>
      <action android:name="com.google.firebase.MESSAGING_EVENT"/>
   </intent-filter>
</service>

<receiver
   android:name="com.xamoom.android.xamoomsdk.Helpers.GeofenceBroadcastReceiver" android:exported="false" >
   <intent-filter >
      <action android:name="com.xamoom.klagenfurt_tourism.GeofecneBroadcastReceiver.name"/>
   </intent-filter>
</receiver>
```

### PushDeviceUtil

[PushDeviceUtil](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/PushDevice/PushDeviceUtil.kt) store your FCM token and the current user location. This is required, because the [pushDevice](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java#L856) function of EnduserApi class will load the token and the current user location from PushDeviceUtil. If one of them is null, the call will not be send to the backend and the device will not be registered for Push.

### PushTokenListener

This class automatically handles the FCM token refresh for you and updates the current [PushDeviceUtil](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/PushDevice/PushDeviceUtil.kt) with the new token.

### GeofenceBroadcastReceiver
Now you have to implement the location change interaction logic. For this you have to read in [LocationRequest]() and [LocationService]() first. Before you start to implement this logic you have to create some parameters for the LocationRequest first. This parameters are **LOCATION_INTERVAL**, **WAIT_INTERVAL** and **SMALLEST_DISPLACEMENT**. After defining them you are now able to start implementing the location change logic.

```kotlin
private fun locationLogic() {
   val mLocationRequest = LocationRequest()
   mLocationRequest.priority = LocationRequest.PRIORITY_HIGH_ACCURACY
   mLocationRequest.interval = LOCATION_INTERVAL
   mLocationRequest.fastestInterval = LOCATION_INTERVAL
   mLocationRequest.smallestDisplacement = SMALLEST_DISPLACEMENT
   mLocationRequest.maxWaitTime =  WAIT_INTERVAL

   val intent = Intent(this, GeofenceBroadcastReceiver::class.java)
   intent.action = this.packageName
   val pendingIntent = PendingIntent.getBroadcast(this, 0, intent, PendingIntent.FLAG_UPDATE_CURRENT)
   LocationServices.getFusedLocationProviderClient(this).requestLocationUpdates(mLocationRequest, pendingIntent)
}
```

Now the GeofenceBroadcastReceiver will be called every time a user changed the location by SMALLEST_DISPLACEMENT meters.

### PushService

As mentioned earlier PushService handles the received FCM messages and sends an Intent via LocationBroadcastManager with the message related data (contentId, title, body). To handle this Broadcast implement the following code lines:

```kotlin
LocalBroadcastManager.getInstance(mContext).registerReceiver(mNotificationReceived,
                IntentFilter("xamoom-push-notification-received"))

private val mNotificationReceived = object : BroadcastReceiver() {
   override fun onReceive(context: Context, intent: Intent) {
      if (intent.extras != null) {
         val extras = intent.extras
         val contentId = extras!!.getString("contentId")
         val title = extras.getString("title")
         val body = extras.getString("body")

         if (contentId != null) {
            // Notification logic here.
         }
      }
   }
}
```
### Show Notification
After successfully get the contentId you have to implement Android´s NotificationCenter logic for your own. The only adjustment you have to do is, to add an intent which have the loaded contentId as extra parameter. Add this Intent as PendingIntent of your Notification. The extras key should be defined in the Activity you want to handle the incoming intent later.

```kotlin
val activityIntent = Intent(context, YourActivity::class.java)
activityIntent.flags = Intent.FLAG_ACTIVITY_NEW_TASK

if (contentId != null) {
   activityIntent.putExtra(YourActivity.EXTRA_CONTENT_NOTIFICATION_ID, contentId)
}

val pendingIntent = PendingIntent.getActivity(context, 0, activityIntent, 0)
```

### Notification interaction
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