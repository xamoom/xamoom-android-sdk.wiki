#### Setup Geo Push

1. Enable FCM [Firebase Console](https://accounts.google.com/signin/v2/sl/pwd?passive=1209600&osid=1&continue=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&followup=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&authuser=0&flowName=GlifWebSignIn&flowEntry=ServiceLogin)
2. Create an App if you don't have one
3. Register your Firebase app in your MainActivity (like [FCM Documentation](https://firebase.google.com/docs/cloud-messaging/android/client))
4. Check for existing token, if a token exists save this token in PushDeviceUtil.
```java
String token = FirebaseInstanceId.getInstance().getToken();

if (token != null) {
   SharedPreferences sharedPref = getApplicationContext().getSharedPreferences(PushDeviceUtil.PREFES_NAME, Context.MODE_PRIVATE);
   PushDeviceUtil util = new PushDeviceUtil(sharedPref);
   util.storeToken(token)
   new EnduserApi("your-api-key", context).pushDevice(util);
}
```
5. Like FCM Documentation implement a FirebaseInstanceIdService class and save the refreshed or new token in onTokenRefresh method.
```java
@Override
public fun onTokenRefresh() {
   super.onTokenRefresh()

   String token = FirebaseInstanceId.getInstance().token ?: return
   SharedPreferences sharedPref = applicationContext.getSharedPreferences(PushDeviceUtil.PREFES_NAME, Context.MODE_PRIVATE)
   PushDeviceUtil util = new PushDeviceUtil(sharedPref);
   util.storeToken(token)
   new EnduserApi("your-api-key", context).pushDevice(util);
}
```
6. Create a Geofence Broadcast Receiver for reacting on location changes.
```java
public class GeofenceBroadcastReceiver extends BroadcastReceiver {
    static String name = "GeofenceBroadcastReceiver.Name";

    @Override
    public void onReceive(Context context, Intent intent) {
        if (intent != null) {
            String action = intent.getAction();
            if (name.equals(action)) {
                LocationResult result = LocationResult.extractResult(intent);
                if (result != null) {
                    List<Location> locations = result.getLocations();
                    SharedPreferences sharedPref = context.getSharedPreferences(PushDeviceUtil.PREFES_NAME,
                            Context.MODE_PRIVATE);
                    PushDeviceUtil util = new PushDeviceUtil(sharedPref);
                    util.storeLocation(locations.get(0));
                    new EnduserApi("your-api-key", context).pushDevice(util);
                }
            }
        }
    }
}
```

and start the Receiver from your Activity.
  ```java
private void updateLocation() {
        LocationRequest mLocationRequest = new LocationRequest();
        mLocationRequest.setPriority(LocationRequest.PRIORITY_HIGH_ACCURACY);
        mLocationRequest.setInterval(LOCATION_INTERVAL);
        mLocationRequest.setFastestInterval(FAST_LOCATION_INTERVAL);
        mLocationRequest.setSmallestDisplacement(SMALLEST_DISPLACEMENT);
        mLocationRequest.setMaxWaitTime(MAX_WAIT_TIME);

        Intent intent = new Intent(getApplicationContext(), GeofenceBroadcastReceiver.class);
        intent.setAction(GeofenceBroadcastReceiver.class.getName());
        PendingIntent pendingIntent = PendingIntent.getBroadcast(getApplicationContext(), 0, intent, PendingIntent.FLAG_UPDATE_CURRENT);

        if (ActivityCompat.checkSelfPermission(getApplicationContext(), Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED && ActivityCompat.checkSelfPermission(getApplicationContext(), Manifest.permission.ACCESS_COARSE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            LocationServices.getFusedLocationProviderClient(getApplicationContext()).requestLocationUpdates(mLocationRequest, pendingIntent);
        }
    }
```
7. Receiving Geo Push Notification with a FirebaseMessagingService. Implementation like FCM Documentation.
  ```java
public class FCMService extends FirebaseMessagingService {
    
    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        super.onMessageReceived(remoteMessage);
        SharedPreferences sharedPreferences = PreferenceManager.getDefaultSharedPreferences(getApplicationContext());
        String contentId = remoteMessage.getData().get("content-id");

        Notification notification = remoteMessage.getNotification();

        if (contentId != null && notification != null) {
            String notificationTitle = notification.getTitle();
            String notificationBody = notification.getBody();

            // Show your notification display logic 
        }
    }
}
```

**Note:** Every Time the FCM token is refreshing or the user changes the location (for your given distance), you should call **new EnduserApi("your-api-key", context).pushDevice(util)**. This function pushes the user location and the current FCM token and registers the device for receiving Geo Push Notifications from the CMS-System.