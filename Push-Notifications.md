#### Setup Geo Push

1. Enable FCM [Firebase Console](https://accounts.google.com/signin/v2/sl/pwd?passive=1209600&osid=1&continue=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&followup=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&authuser=0&flowName=GlifWebSignIn&flowEntry=ServiceLogin)
2. Create an App if you don't have one
3. Register your Firebase app in your MainActivity (like Firebase Documentation)
4. Check for existing token, if a token exists save this token in PushDeviceUtil.
```java
String token = FirebaseInstanceId.getInstance().getToken();

if (token != null) {
   SharedPreferences sharedPref = getApplicationContext().getSharedPreferences(PushDeviceUtil.PREFES_NAME, Context.MODE_PRIVATE);
   PushDeviceUtil util = new PushDeviceUtil(sharedPref);
   util.storeToken(token)
   EnduserApi("your-api-key", context).pushDevice(util);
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
   EnduserApi("your-api-key", context).pushDevice(util);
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

#### Setup Notifications

1. Add our provided APPID & your Firebase App Project id to your `AndroidManifest.xml`

  **HINT:** The `PW_PROJECT_ID` must start with an **A**.

  ```xml
  <meta-data android:name="PW_APPID" android:value="XXXXX-XXXXX" />
  <meta-data android:name="PW_PROJECT_ID" android:value="A123456789012" />
  ```
2. Extend your `MainActivity` with the `XamoomPushActivity`


Now your app will automatically show push notifications and open your app if you click your application.

#### Custom Notification Factory

You can also change the default notification displayed by our SDK.

1. Create a new class and extend the `XamoomNotificationFactory`
2. Register the custom factory in your MainActivity
  ```java
  registerNotificationFactory(new CustomNotification());
  ```
3. Override the `onGenerateNotification` method
4. Create your notification and return it

#### Custom Notification Handler

You can change what happens, when your user clicks the notification.

1. Create new class and extend `BroadcastReceiver`
2. Add the receiver & meta-data with your class to your `AndroidManifest.xml`
  ```xml
  <receiver android:name=".NotificationHandler"></receiver>
  <meta-data android:name="XAMOOM_PUSH_HANDLE"
             android:value="com.xamoom.android.xamoomsdkexample.NotificationHandler"/>
  ```
3. The intent extras will contain a xamoom contentId
  ```
  String contentId = intent.getExtras().getString(XamoomPushActivity.CONTENT_ID_NAME)
  ```
4. Start whatever Activity you like