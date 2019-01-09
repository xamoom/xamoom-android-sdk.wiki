In this guide you will learn about all the different ways of loading spots like getting a spot with a given id, by tags, by location or name. All following calls are defined in [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java).

## Spot by id

There is one way to load one specific spot from our backend and that is by Id.

```kotlin
enduserApi.getSpot("spotId", object : APICallback<Spot, List<Error>> {
   override fun finished(result: Spot?) {
      val spot = result ?: return
      print("Content: ${spot.name}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

# Query Spots
The SDK also implements calls for loading several spots. The result of these calls includes a list of [Spot](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/Spot.java), a bool flag "hasMore", a String "cursor" and an Error. All of these fields are also optional and can be null.

## Sort
You can define the ordering, ascending or decending. You can also specify the attribute that should be used to sort the list. All available sorting options are listed in [SpotSortFlags](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/SpotSortFlags.java).

## Radius
This will limit the result to spots within the given radius (meters) around a location. This only works if you also specify the center location in the query.

## Options
This is used to define if you also want to include the markers or content in the result and also if you want spots with a physical location only. See -> [SpotFlags](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/SpotFlags.java). 

### Spots with tags
One of the most common ways to load a spot array is with tags. A popular use case is to load and show all spots for a specific topic, like landmarks.

```kotlin
val tags = mutableListOf("landmarks")
enduserApi.getSpotsByTags(tags, null, null, object : APIListCallback<List<Spot>, List<Error>> {
   override fun finished(result: List<Spot>?, cursor: String?, hasMore: Boolean) {
      val spots = result ?: return
      print("Spot size: ${spots.size}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

### Spots with location
Another way to load spots is around a location. For this you need the location and set a specific radius.

```swift
enduserApi.getSpotsByLocation(location, radius, null, null, object : APIListCallback<List<Spot>, List<Error>> {
   override fun finished(result: List<Spot>?, cursor: String?, hasMore: Boolean) {
      val spots = result ?: return
      print("Spot size: ${spots.size}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

### Spots with name
You can also load spots with a String as part of their name. So if you have one or more spot names containing this name, you are using this kind of call.

```kotlin
enduserApi.searchSpotsByName("Klagenfurt", 100, null, null, null, object : APIListCallback<List<Spot>, List<Error>> {
   override fun finished(result: List<Spot>?, cursor: String?, hasMore: Boolean) {
      val spots = result ?: return
      print("Spot size: ${spots.size}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

## Next Step
* [Show Spot](https://github.com/xamoom/xamoom-android-sdk/wiki/Show-spots)