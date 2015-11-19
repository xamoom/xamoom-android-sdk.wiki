## Intro

Besides NFC and QR xamoom is also ready for Beacons. We use iBeacons with our specific UUID, a system specific major (you find it in your system settings) and minors.

**UUID**: de2b94ae-ed98-11e4-3432-78616d6f6f6d

## Setup XamoomBeaconService

With these simple steps, you will be able to monitor & range beacons when the app is in fore- and background.

### 1.) Create a class and extend Application

```java
public class XamoomBeaconDemo extends Application {
...
```

### 2.) Add new class to your manifest

```xml
...
 <application
        android:name="com.xamoom.android.xamoombeacondemo.XamoomBeaconDemo"
...
```

### 3.) Setup XamoomBeaconService

```java
XamoomBeaconService.getInstance(getApplicationContext()).startBeaconService(MAJOR_ID);
```
XamoomBeaconService will now automatically monitor beacons.

## Settings & Broadcasts

### AutomaticRanging

This will start automatic beacon ranging, after you enter your beacon region.

```java
XamoomBeaconService.getInstance(getApplicationContext()).automaticRanging = true;
```

### ApproximateDistanceRanging

This will enable the immediate, near and far beacon broadcasts.

Distance:
* immediate: below 0.5m
* near: between 0.5m and 3.0m
* far: over 3.0m

```java
XamoomBeaconService.getInstance(getApplicationContext()).approximateDistanceRanging = true
```

### Broadcasts

XamoomBeaconService will now send you broadcasts when:

| Broadcast ID | Info |
| --- | --- |
| `XamoomBeaconService.BEACON_SERVICE_CONNECT_BROADCAST` | BeaconService is ready
| `XamoomBeaconService.ENTER_REGION_BROADCAST` | You did enter your beacon region
| `XamoomBeaconService.EXIT_REGION_BROADCAST` | You did exit your beacon region
| `XamoomBeaconService.FOUND_BEACON_BROADCAST` | Ranged beacons 
| `XamoomBeaconService.NO_BEACON_BROADCAST` | No beacons ranged
| `XamoomBeaconService.IMMEDIATE_BEACON_BROADCAST` | Ranged immediate beacons
| `XamoomBeaconService.NEAR_BEACON_BROADCAST` | Ranged near beacons
|`XamoomBeaconService.FAR_BEACON_BROADCAST` | Ranged far beacons

**FOUND_BEACON_BROADCAST Example**

`ArrayList<Beacon> beacons` is *unsorted*.

```java
...
registerReceiver(mFoundBeaconsReceiver, new IntentFilter(XamoomBeaconService.FOUND_BEACON_BROADCAST));
...
private final BroadcastReceiver mFoundBeaconsReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            ArrayList<Beacon> beacons = intent.getParcelableArrayListExtra(XamoomBeaconService.BEACONS);
    };
```

Works exactly the same for `IMMEDIATE_BEACON_BROADCAST`, `NEAR_BEACON_BROADCAST` and `FAR_BEACON_BROADCAST`.

## XamoomBeaconService Methods

**Note:** Call after `XamoomBeaconService.BEACON_SERVICE_CONNECT_BROADCAST`.

#### [setBackgroundScanningSpeeds(int betweenScanPeriod, int scanPeriod)](http://xamoom.github.io/xamoom-android-sdk/docs/com/xamoom/android/XamoomBeaconService.html#setBackgroundScanningSpeeds-int-int-)
Modifies the background scanning speeds in ms. 
ScanPeriod should not be below 1100ms.

#### [setForegroundScanningSpeeds(int betweenScanPeriod, int scanPeriod)](http://xamoom.github.io/xamoom-android-sdk/docs/com/xamoom/android/XamoomBeaconService.html#setForegroundScanningSpeeds-int-int-)
Modifies the foreground scanning speeds in ms.
ScanPeriod should not be below 1100ms.

#### [startRangingBeacons()](http://xamoom.github.io/xamoom-android-sdk/docs/com/xamoom/android/XamoomBeaconService.html#startRangingBeacons--)
Will start the ranging of beacons.

#### [stopRangingBeacons()](http://xamoom.github.io/xamoom-android-sdk/docs/com/xamoom/android/XamoomBeaconService.html#stopRangingBeacons--)
Will stop the ranging of beacons

#### [startMonitoringRegion()](http://xamoom.github.io/xamoom-android-sdk/docs/com/xamoom/android/XamoomBeaconService.html#startMonitoringRegion--)
Will start the (background)monitoring.

#### [stopMonitoringRegion()](http://xamoom.github.io/xamoom-android-sdk/docs/com/xamoom/android/XamoomBeaconService.html#stopMonitoringRegion--)
Will stop the (background)monitoring.

## Content from Beacons

To get content bound to a beacon, use the [getContentByLocationIdentifier](https://github.com/xamoom/xamoom-android-sdk/wiki/API-Calls#getcontentbylocationidentifierjavalangstring-locationidentifier-boolean-style-boolean-menu-javalangstring-language-apicallback-callback) call. 

**Example**

```java
XamoomEndUserApi.getInstance(this.getApplicationContext(), API_KEY)
.getContentByLocationIdentifier(mBeaconMinor, mBeaconMajor, false, false, null, 
         new APICallback<ContentByLocationIdentifier>() {
            @Override
            public void finished(ContentByLocationIdentifier contentByLocationIdentifier) {
                Log.v(LOG_TAG, "Works: " + contentByLocationIdentifier.getContent().getTitle());
            }

            @Override
            public void error(RetrofitError retrofitError) {
                Log.v(LOG_TAG, "Error: " + retrofitError.getMessage());
            }
        });
```

## Background Notifications

To send the user notifications from background, you have to send them from your class that extends Application.

**Example**

```java
public class XamoomBeaconDemo extends Application {

    private static final String TAG = "BEACON";
    private static final int NOTIFICATION_ID = 1;
    private static final String MAJOR_ID = "52414";

    private Notification notification;

    @Override
    public void onCreate() {
        super.onCreate();
        XamoomBeaconService.getInstance(getApplicationContext()).startBeaconService(MAJOR_ID);

        registerReceiver(mEnterRegionBroadCastReciever, new IntentFilter(XamoomBeaconService.ENTER_REGION_BROADCAST));
    }

 private final BroadcastReceiver mEnterRegionBroadCastReciever = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {

            Intent activityIntent = new Intent(XamoomBeaconDemo.this, MainActivity.class);
            activityIntent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);

            PendingIntent pendingIntent = PendingIntent.getActivity(context, 0,
                    activityIntent, 0);

            NotificationCompat.Builder notificationBuilder = new NotificationCompat.Builder(getApplicationContext());
            notificationBuilder
                    .setContentTitle("Beacon near you")
                    .setContentText("Discover something new")
                    .setContentInfo("Beacon")
                    .setContentIntent(pendingIntent)
                    .setSmallIcon(R.drawable.ic_xamoom_ble)
                    .setStyle(new NotificationCompat.BigTextStyle().bigText("BigText"));
            Notification notification = notificationBuilder.build();

            NotificationManagerCompat notificationManager = NotificationManagerCompat.from(getApplicationContext());
            notificationManager.notify(NOTIFICATION_ID, notification);
        }
    };
```

**Note:**
You can open an activity from background/notification, but you should add `singleInstance` to your manifest to don't have multiple copies of your activity running.
```xml
<activity
            android:name=".MainActivity"
            android:launchMode="singleInstance">
```

## Android Beacon Library

We use the [android-beacon-library](https://github.com/AltBeacon/android-beacon-library) for our XamoomBeaconService.

```
Copyright 2014 Radius Networks

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```