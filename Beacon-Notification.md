Once you have implemented the Beacon logic and you successfully ranged your beacons, you are now ready for implementing Notifications. So the user will be noticed when the app is in background and a beacon is ranged.

To show this Notifications read in [LocalBroadcastManager](https://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager), [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver) and Androids [Notification implementation guide](https://developer.android.com/training/notify-user/build-notification). Here you will learn how to show a Notification after successfully range a beacon.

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
