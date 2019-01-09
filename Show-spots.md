Once you have loaded your spots in any kind of way we described in the [Load spots](https://github.com/xamoom/xamoom-android-sdk/wiki/Load-spots) guide, you are now ready to show them on a MapView.

## Usage
First of all you have to implement a MapView in an Activity or Fragment like described [here](https://developers.google.com/maps/documentation/android-sdk/map). After successfully implemented the MapView logic, load your spots. 

```kotlin
enduserApi.getSpotsByTags(tags, null, null, object : APIListCallback<List<Spot>, List<Error>> {
   override fun finished(result: List<Spot>?, cursor: String?, hasMore: Boolean) {
      spots = result ?: return
   }
   
   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

When you loaded your spot list successfully, add the spots as GoogleMaps Marker´s to the map. This happens in the **onMapReady** function of the onMapReadyCallback.
```kotlin
override fun onMapReady(p0: GoogleMap?) {
   googleMap = p0 ?: return
   for (spot in spots) {
      val latLng = LatLng(spot.location.latitude, spot.location.longitude)
      googleMap.addMarker(MarkerOptions().title(spot.name).position(latLng))
   }
}
```  

You are also able to customize your markers on the map. For this check the implementation guide [here](https://developers.google.com/maps/documentation/android-sdk/marker).