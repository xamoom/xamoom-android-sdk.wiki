All xamoom APIs follow the json:api convetions. These shared conventions, increase productivity, take advantage of generalized tooling. Before getting started with our API you should inform yourself about these conventions at [jsonapi.org](http://jsonapi.org/).
After you've done that keep on reading of how the [xamoom API](https://github.com/xamoom/xamoom.github.io/wiki/Overall-API-concepts) is structured and how we implemented these conventions for different use cases. 

If you finished reading in our API concepts, its time to learn how to use the [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java) and how to handle calls to our backend.

## Usage

To get data from our backend you need to use the EnduserApi class. To make it work properly, you only have to create an instance of the EnduserApi class with your APIKEY.

```kotlin
val enduserApi = EnduserApi("API_KEY", this)
```

EnduserApi functions, handle the api call results with CallbackListeners. There are two different kind of Listeners. The [ApiCallback](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/APICallback.java) should be used when you want to handle single results, like one content and the [ApiListCallback](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/APIListCallback.java) for handling list results, like a list of contents. 

## Handle result

As mentioned earlier there are two ways to handle API Calls result. Both of them are defined as Interfaces and have two functions, **finished** and **error**. The ApiCallback´s finish function has only one parameter, the **result**. The ApiListCallback´s finish function also have the result parameter, but also there are the **cursor** and **hasMore** parameter. This two parameter are needed for handling paging.

In both Interfaces the error function has a list of errors as parameter. These errors are from type [morpheus error](https://github.com/xamoom/Morpheus/blob/master/morpheus/src/main/java/at/rags/morpheus/Error.java), which is also a xamoom class. For using this class you added **'com.xamoom.android:morpheus:0.5.2'** earlier to your dependencies in the app.gradle file.  

## Make your first call

Now its time to make your first call. The best practice is to load your system with the getSystem function of the EnduserApi class.

```kotlin
enduserApi.getSystem(object : APICallback<System, List<Error>> {
   override fun finished(result: System?) {
      val system = result ?: return
      print("System name: ${system.name}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

## Never hardcode ids!

**This is very important!** Never ever hardcode any Id in your application. Not even the one of your system. Always use your API key to get your system, without id and from there on use the relationships to get objects like Style or Settings. Also never hardcode Content Ids, always query for them by tags or use location identifiers to get content that is connected to a place or object. This will make your life a lot easier and it makes your solution a lot more flexible.

For a more details read the [API Model Specification](https://github.com/xamoom/xamoom.github.io/wiki/API-Model-Specifications).

## Next Steps
* [Working with Pages](https://github.com/xamoom/xamoom-android-sdk/wiki/Working-with-pages)
* [Working with Spots](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-spots)