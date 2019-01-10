When you start working with Beacons, first check if all required Beacon informations are available. These informations are the Beacon major ID and the Beacon UUID. Both can be found in the xamoom CMS, just open Markers and select any of your listed markers. Now you can see your app related Beacon UUID and major ID.

For monitoring and ranging Beacons we use the [alt-beacon-library](https://github.com/AltBeacon/android-beacon-library). Read in this library to properly work with Beacons later on.

## Setup
First of all you have to register the ScanJob service, of the beacon library in your Manifesrt.

```html
<service android:name="org.altbeacon.beacon.service.ScanJob" android:permission="android.permission.BIND_JOB_SERVICE">
   <meta-data android:name="immediateScanJobId" android:value="208352939" />
   <meta-data android:name="periodicScanJobId" android:value="208352940" />
</service>
```

After Manifest setup you have to implement the BeaconConsumer, MonitorNotifier and the RangeNotifier to your class. With them you are able to use all Beacon related functions.

```kotlin
class BeaconHelper: RangeNotifier, MonitorNotifier, BeaconConsumer {
...
}
```

For using this class properly create an instance where the context will be set. Since Android 8, the background scanning periods of your beacon manager are an important topic. You are able to set the background scanning period of the BeaconManager for your own. Define them also in the companion object.

```kotlin
companion object {
   fun instance(context: Context): BeaconHelper {
      val helper = BeaconHelper()
      helper.context = context
      return helper
   }
   val BETWEEN_SCAN_PERIOD = 40000L
   val SCAN_PERIOD = 2200L
   val FAST_INSIDE_SCANNING_BETWEEN_SCAN_PERDIO = 5000L
}
```

To set the times periods of the beaconManager you have to set the **backgroundBetweenScanPeriod** and **backgroundScanPeriod**.

```kotlin
/**
* Change the backgroundScanningSpeed from the beaconManager.
*
* @param betweenScanPeriod Value in ms to wait between scans.
* @param scanPeriod Value in ms to scan for beacons. Should not be below 1100 ms.
*/
fun setBackgroundScanningSpeeds(betweenScanPeriod: Long, scanPeriod: Long) {
   beaconManager.backgroundBetweenScanPeriod = betweenScanPeriod
   beaconManager.backgroundScanPeriod = scanPeriod

   try {
      beaconManager.updateScanPeriods()
   } catch (e: RemoteException) {
      print("Failed to update background scan periods:  ${e.message}")
   }
}
```

After that you have only have to update your beacon managers time periods with **updateScanPeriods**.

### BeaconManager

The BeaconManager handles all Beacon related logics like ranging for beacons and beacon region handling. To setup the BeaconManager add a function where all important parameters will be set.

```kotlin
fun setupBeaconHelper() {
   region = Region("uniqueID", Identifier.parse("beaconUUID"), Identifier.parse("beacon_major"), null)

   beaconManager = BeaconManager.getInstanceForApplication(context)
   beaconManager.beaconParsers.add(BeaconParser().setBeaconLayout("m:2-3=0215,i:4-19,i:20-21,i:22-23,p:24-24"))
   beaconManager.addMonitorNotifier(this)
   beaconManager.addRangeNotifier(this)
   beaconManager.bind(this)
}
```

In this function you have to initialize your region with an unique ID, your Beacon UUID and your beacon major id to0. For parsing ranged beacons correct add a BeaconParser to your manager as described above.

### BeaconConsumer
There are four functions you have to implement when you are using the BeaconConsumer class. These functions will handle the ServiceConnection of the BeaconManager and also when a service is connected.

```kotlin
override fun getApplicationContext(): Context {
   return context
}

override fun unbindService(p0: ServiceConnection?) {
   context.unbindService(p0)
}

override fun bindService(p0: Intent?, p1: ServiceConnection?, p2: Int): Boolean {
   return context.bindService(p0, p1, p2)
}

/**
* Will be called, when the beaconManager is ready to be used.
*/
override fun onBeaconServiceConnect() {
   setBackgroundScanningSpeeds(BETWEEN_SCAN_PERIOD, SCAN_PERIOD)
}
```

The **onBeaconServiceConnect** function triggers when the beaconManager is ready to use, so this is the best place to set your background scan period times.

### MonitorNotifier

This Interface with its three functions, handles entering and leaving a Region.

```kotlin
override fun didEnterRegion(p0: Region?) {
   beaconManager.startRangingBeaconsInRegion(region)
   setBackgroundScanningSpeeds(FAST_INSIDE_SCANNING_BETWEEN_SCAN_PERDIO, SCAN_PERIOD)
}

override fun didExitRegion(p0: Region?) {
   beaconManager.stopRangingBeaconsInRegion(region)
   setBackgroundScanningSpeeds(BETWEEN_SCAN_PERIOD, SCAN_PERIOD)
}

override fun didDetermineStateForRegion(p0: Int, p1: Region?) {
   // Will be called when the regions monitoring state changes.
}
```

In **didEnterRegion** you should increase your background scan periods, because so you will range beacons even faster. When the user leaves a region it will make sense to "reset" the scan period times. Also you have to start the beacon ranging for your Region here. Just call **startRangingBeaconsInRegion**.

### RangeNotifier
After setting up the region logic you have to implement the RangeNotifier. This class with its only one important function, **didRangeBeaconsInRegion**, will be triggered when Beacon´s are ranged in your region. This is the place where you implement your Beacon logic.

```kotlin
override fun didRangeBeaconsInRegion(p0: MutableCollection<Beacon>?, p1: Region?) {
   val beacons = p0 ?: return
   for (beacon in beacons.iterator()) {
      print("Distance to beacon: ${beacon.distance}")
   }
}
```  

## Next Step
* [Beacon Notification](https://github.com/xamoom/xamoom-android-sdk/wiki/Beacon-Notification)
