In this topic you will learn how to handle Push Notification, register a device for GeoPush and how to handle GeoPush.

With our push notification service you can either send a notification to every user, or just a selected group of users who are in a certain radius around a point.
To handle them in your app, you have to implement [Fire Base Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/android/client).

When you successfully set up Firebase in your project, you just have to register the device on our backend. This is done using the **pushDevice()** function of [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java).

## Implementation

For using Push you have to store your FCM token in our [PushDeviceUtil](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/PushDevice/PushDeviceUtil.kt), this class stores the token in the SharedPreferences. This is required, because the [pushDevice](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java#L856) function of EnduserApi class will load the token and the current user location from PushDeviceUtil. If one of them is null, the call will not be send to the backend and the device will not be registered for Push.

Every time the FCM token is refreshing or the user changes the location, you have to call the **pushDevice** function. So you will update the current device with a new token or the new user location.

### FCM token
In the FirebaseInstanceIdService **onTokenRefresh** function, you have to store the token in the PushDeviceUtil and call the **pushDevice** function.

```kotlin
override fun onTokenRefresh() {
   super.onTokenRefresh()

   val token = FirebaseInstanceId.getInstance().token ?: return
   val sharedPref = applicationContext.getSharedPreferences(PushDeviceUtil.PREFES_NAME, Context.MODE_PRIVATE)
   val util = PushDeviceUtil(sharedPref)
   util.storeToken(token)
   enduserApi.pushDevice(util)
}
```

Also call this codlins in your "main" activity, where you initialized your FirebaseApp.

### User location
Push Notifications should also get the current user location to work as expected. For getting the current user location implement a GeofenceBroadcastReceiver for handling location changes.

First you have to add a BroadcastReceiver to your project. There you have to define a static name for handling the receiver properly. Also you have to implement the following code lines to the **onReceive** function.

```kotlin
val intent = intent ?: return
val action = intent.action

if (name == action) {
   val result = LocationResult.extractResult(intent) ?: return
   val locations = result.locations
   val sharedPref = context!!.getSharedPreferences(PushDeviceUtil.PREFES_NAME, Context.MODE_PRIVATE)
   val util = PushDeviceUtil(sharedPref)
   util.storeLocation(locations[0])
   enduserApi.pushDevice(util)
} 
```

After implementing this GeofenceBroadcastReceiver you have to register it in the Manifest.

```html
<receiver android:name=".GeofenceBroadcastReceiver"android:exported="false" >
   <intent-filter >
       <action android:name="your.package.GeofenceBroadcastReceiver.name"/>
   </intent-filter>
</receiver>
```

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
        intent.action = GeofenceBroadcastReceiver.name
        val pendingIntent = PendingIntent.getBroadcast(this, 0, intent, PendingIntent.FLAG_UPDATE_CURRENT)

        LocationServices.getFusedLocationProviderClient(this).requestLocationUpdates(mLocationRequest, pendingIntent)
}
```

Now the GeofenceBroadcastReceiver will be called every time a user changed the location by SMALLEST_DISPLACEMENT meters.

### Show Notification
To show a Notification you have to get the content related data out of the RemoteMessage in **onMessageReceived**  of your FirebaseMessagingService. To avoid showing notifications twice, we get all of the notification related parameters, in the "data payload" of the RemoteMessage. This logic also ensure background and foreground handling of the notification. A more detailed description will you find [here](https://firebase.google.com/docs/cloud-messaging/concept-options).

```kotlin
override fun onMessageReceived(remoteMessage: RemoteMessage) {
   super.onMessageReceived(remoteMessage)
   sharedPreferences = PreferenceManager.getDefaultSharedPreferences(applicationContext)
   val data = remoteMessage.data ?: return
   val contentId = data["content-id"]
   val title = data["title"]
   val body = data["body"]

   //Show notification logic here
}
```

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