When you start working with Beacons, first check if all required Beacon informations are available. These informations are the Beacon major ID and the Beacon UUID. Both can be found in the xamoom CMS, just open Markers and select any of your listed markers. Now you can see your app related Beacon UUID and major ID.

The xamoom SDK will do all the beacon ranging and loading work for you. To properly setup our XamoomBeaconService class some steps are required.

For monitoring and ranging Beacons we use the [alt-beacon-library](https://github.com/AltBeacon/android-beacon-library). Read in this library to properly work with Beacons later on.

## Setup
First of all you have to setup the XamoomBeaconSerivice class. 

```kotlin
val api = EnduserApi("APIKEY", getApplicationContext(), "BEACON_MAJOR")
val beaconService = XamoomBeaconService.getInstance(getApplicationContext(), api)
```

## Usage

After setting up the EnduserApi, you have to start the Beacon ranging. 

```kotlin
beaconService.startBeaconService()
beaconService.automaticRanging = true
```

When setting automaticRanging true, the XamoomBeaconService class automatically starts ranging Beacons when didEnterRegion gets called and automatically stops ranging Beacons when didExitRegion gets called. Both functions are from the [alt-beacon-library](https://github.com/AltBeacon/android-beacon-library).

After starting the Service you have the opportunity to implement multiple LocalBroadcastManager. You only have to enter the IntentFilter action with the correct XamoomBeaconService key.

Following IntentFilter actions are available.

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
LocalBroadcastManager triggers when Beacons are ranged and contents for minor ID are available.

When the BroadcastReceiver is called, you will get the ranged beacons and the connected contents as extra of the BroadcastReceivers Intent.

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
LocalBroadcastManager triggers when Beacons are ranged and no contents for minor ID are available.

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