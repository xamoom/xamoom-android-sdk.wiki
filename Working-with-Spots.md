By now you should know how to make an [API Call](https://github.com/xamoom/xamoom-android-sdk/wiki/API-Calls) to our backend and how to use the EnduserApi, so it's time to learn how to load spots. In the SDK you'll find them by the name [Spot](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/Spot.java). This class maps any spot JSON result, to a usable object to work with. Spot contains all attributes of a spot, like the location (latitude and longitude), name and so on and also all markers as a List of [Marker](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/Marker.java) bound to this spot, but only if you query for spots and specify that you also want the markers to be included. 

## Load spots

There are multiple ways to load spots with our SDK. For more details about that head over to the [Load spots](https://github.com/xamoom/xamoom-android-sdk/wiki/Load-spots) guide.
 
## Show spots

Once you understand how to load spots, you need to know how to display them. A detailed implementation can be found in the [Show spots](https://github.com/xamoom/xamoom-android-sdk/wiki/Show-spots) guide.

## Next step
* [Working with pages](https://github.com/xamoom/xamoom-android-sdk/wiki/Working-with-pages)