When you start working with Beacons, first check if all required Beacon informations are available. These informations are the Beacon major ID and the Beacon UUID. Both can be found in the xamoom CMS, just open Markers and select any of your listed markers. Now you can see your app related Beacon UUID and major ID.

For monitoring and ranging Beacons we use the [alt-beacon-library](https://github.com/AltBeacon/android-beacon-library). Read in this library to properly work with Beacons later on.

## Setup

First of all you have to implement the BeaconConsumer, MonitorNotifier and the RangeNotifier to your class. With this you are able to use all Beacon related function for handling beacons.

```kotlin
class BeaconHelper: RangeNotifier, MonitorNotifier, BeaconConsumer {
...
}
```



