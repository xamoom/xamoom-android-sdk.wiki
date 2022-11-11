## Deprecated
Replaced by: https://github.com/xamoom/xamoom-android-sdk/blob/dev/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/BeaconService.kt

When you start working with Beacons, first check if all required Beacon information are available. These are the Beacon major ID and the Beacon UUID. Both can be found in the xamoom CMS, just open Markers and select any of your listed markers. Now you can see your app related Beacon UUID and major ID.

If one or more Beacons are ranged, the XamoomBeaconService class will load the connected content item automatically. To properly setup our XamoomBeaconService class some steps are required.

For monitoring and ranging Beacons we use the [alt-beacon-library](https://github.com/AltBeacon/android-beacon-library). Read in this library to properly work with Beacons later on.

## Setup
First of all you have to setup the XamoomBeaconSerivice class. 

```kotlin
val api = EnduserApi("APIKEY", getApplicationContext(), "BEACON_MAJOR")
val beaconService = XamoomBeaconService.getInstance(getApplicationContext(), api)
```

## Usage

After set up the Service class, you have to start the Beacon monitoring. 

```kotlin
beaconService.startBeaconService()
beaconService.automaticRanging = true
```

When setting **automaticRanging** to true, the XamoomBeaconService class automatically starts and stops ranging Beacons. When **didEnterRegion** gets called the Service will start ranging for Beacons and when didExitRegion gets called the Service stops ranging for Beacons. Both functions are from the [alt-beacon-library](https://github.com/AltBeacon/android-beacon-library).

XamoomBeaconService sends multiple broadcasts of Intents for certain reasons. To receive these broadcasts, register them with the specific action key.

### ENTER_REGION_BROADCAST
LocalBroadcastManager triggers when user enters a Beacon region.

```kotlin
LocalBroadcastManager.getInstance(mContext).registerReceiver(mEnterRegionReceiver,
                IntentFilter(XamoomBeaconService.ENTER_REGION_BROADCAST))
```

### EXIT_REGION_BROADCAST
LocalBroadcastManager triggers when user leave a Beacon region.

```kotlin
LocalBroadcastManager.getInstance(mContext).registerReceiver(mExitRegionReceiver,
                IntentFilter(XamoomBeaconService.EXIT_REGION_BROADCAST))
```

### FOUND_BEACON_BROADCAST
LocalBroadcastManager triggers when Beacons are ranged and content items for minor ID are available.

When the BroadcastReceiver is called, you will get the ranged beacons and the connected content items as extra of the BroadcastReceivers Intent.

```kotlin
LocalBroadcastManager.getInstance(mContext).registerReceiver(mFoundBeaconsReceiver,
                IntentFilter(XamoomBeaconService.FOUND_BEACON_BROADCAST))

private val mFoundBeaconsReceiver = object : BroadcastReceiver() {
   override fun onReceive(context: Context, intent: Intent) {
      if (intent.extras != null) {
         val beacons = intent.extras!!.getParcelableArrayList<Beacon>(XamoomBeaconService.BEACONS)
         val contents = intent.extras!!.getParcelableArrayList<Content>(XamoomBeaconService.CONTENTS)
      }
   }
}
```
### NO_BEACON_BROADCAST
LocalBroadcastManager triggers when Beacons are ranged and no content items for minor ID are available.

```kotlin
LocalBroadcastManager.getInstance(mContext).registerReceiver(mNoBeaconsFoundReceiver,
                IntentFilter(XamoomBeaconService.NO_BEACON_BROADCAST))
```

### BEACON_SERVICE_CONNECT_BROADCAST
LocalBroadcastManager triggers when Beacon service is connected.

```kotlin
LocalBroadcastManager.getInstance(mContext).registerReceiver(mBeaconServiceConntectedReceiver,
                IntentFilter(XamoomBeaconService.BEACON_SERVICE_CONNECT_BROADCAST))
```

## Next Step
* [Beacon Notification](https://github.com/xamoom/xamoom-android-sdk/wiki/Beacon-Notification)