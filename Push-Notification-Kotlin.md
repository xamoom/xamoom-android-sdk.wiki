#### Setup Geo Push

1. Enable FCM [Firebase Console](https://accounts.google.com/signin/v2/sl/pwd?passive=1209600&osid=1&continue=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&followup=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&authuser=0&flowName=GlifWebSignIn&flowEntry=ServiceLogin)
2. Create an App if you don't have one
3. Register your Firebase app in your MainActivity (like [FCM Documentation](https://firebase.google.com/docs/cloud-messaging/android/client))
4. Check for existing token, if a token exists save this token in PushDeviceUtil.
```kotlin
val token = FirebaseInstanceId.getInstance().token

        if (token != null) {
            val sharedPref = applicationContext.getSharedPreferences(PushDeviceUtil.PREFES_NAME,
                    Context.MODE_PRIVATE)
            val util = PushDeviceUtil(sharedPref)
            util.storeToken(token)
            EnduserApi("your-api-key", applicationContext).pushDevice(util)
        }
```
5. Like FCM Documentation implement a FirebaseInstanceIdService class and save the refreshed or new token in onTokenRefresh method.
```kotlin
override fun onTokenRefresh() {
        super.onTokenRefresh()

        val token = FirebaseInstanceId.getInstance().token ?: return
        val sharedPref = applicationContext.getSharedPreferences(PushDeviceUtil.PREFES_NAME,
                Context.MODE_PRIVATE)
        val util = PushDeviceUtil(sharedPref)
        util.storeToken(token)
        EnduserApi("your-api-key", applicationContext).pushDevice(util)
    }
```
6. Create a Geofence Broadcast Receiver for reacting on location changes.
```kotlin
class GeofenceBroadcastReceiver: BroadcastReceiver() {

    override fun onReceive(context: Context, intent: Intent?) {
        if (intent != null) {
            val action = intent.action
            if (name.equals(action)) {
                val result = LocationResult.extractResult(intent)
                if (result != null) {
                    val locations = result.locations
                    val sharedPref = context!!.getSharedPreferences(PushDeviceUtil.PREFES_NAME,
                            Context.MODE_PRIVATE)
                    val util = PushDeviceUtil(sharedPref)
                    util.storeLocation(locations[0])
                    EnduserApi("your-api-key", applicationContext).pushDevice(util)
                }
            }
        }
    }

    companion object {
        const val name: String = "villach_receiver_name"
    }
```

and start the Receiver from your Activity.
  ```kotlin
@SuppressLint("MissingPermission")
    private fun updateLocation() {
        val mLocationRequest = LocationRequest()
        mLocationRequest.priority = LocationRequest.PRIORITY_HIGH_ACCURACY
        mLocationRequest.interval = LOCATION_INTERVAL
        mLocationRequest.fastestInterval = FASTEST_LOCATION_INTERVAL
        mLocationRequest.smallestDisplacement = SMALLEST_DISPLACEMENT
        mLocationRequest.maxWaitTime = MAX_WAIT_INTERVAL

        val intent = Intent(this, GeofenceBroadcastReceiver::class.java)
        intent.action = GeofenceBroadcastReceiver.name
        val pendingIntent = PendingIntent.getBroadcast(this, 0, intent, PendingIntent.FLAG_UPDATE_CURRENT)

        LocationServices.getFusedLocationProviderClient(this).requestLocationUpdates(mLocationRequest, pendingIntent)
    }
```
7. Receiving Geo Push Notification with a FirebaseMessagingService. Implementation like FCM Documentation.
  ```kotlin
class FCMService: FirebaseMessagingService() {

    @Inject
    lateinit var sharedPreferences: SharedPreferences

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)
        Log.e("FCM_Notification", remoteMessage.data.toString())
        sharedPreferences = PreferenceManager.getDefaultSharedPreferences(applicationContext)
        val contentId = remoteMessage.data["content-id"]

        val notification = remoteMessage.notification

        if (contentId != null && notification != null) {
            val notificationTitle = notification.title ?: "Title"
            val notificationBody = notification.body ?: "Body"

            // Show your notification logic
        }
    }
}
```

**Note:** Every Time the FCM token is refreshing or the user changes the location (for your given distance), you should call **new EnduserApi("your-api-key", context).pushDevice(util)**. This function pushes the user location and the current FCM token and registers the device for receiving Geo Push Notifications from the CMS-System.