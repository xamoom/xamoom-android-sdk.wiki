All xamoom APIs follow the json:api convetions. These shared conventions, increase productivity, take advantage of generalized tooling. Before getting started with our API you should inform yourself about these conventions at [jsonapi.org](http://jsonapi.org/).
After you've done that keep on reading about how the [xamoom API](https://github.com/xamoom/xamoom.github.io/wiki/Overall-API-concepts) is structured and how we implemented these conventions for different use cases. 

If you finished reading in our API concepts, it's time to learn how to use the [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java) and how to handle calls to our backend.

## Usage

To get data from our backend you need to use the EnduserApi class. To make it work properly, you only have to create an instance of the EnduserApi class with your APIKEY.

```kotlin
val enduserApi = EnduserApi("API_KEY", this)
```

EnduserApi functions, handle the api call results with CallbackListeners. There are two different kind of Listeners. The [ApiCallback](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/APICallback.java) is used when you want to handle single object results, like one content item and the [ApiListCallback](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/APIListCallback.java) for handling list results, like a list of content items. 

## Handle result

As mentioned earlier there are two ways to handle API Call results. Both of them are defined as Interfaces and have two functions, **finished** and **error**. The ApiCallback´s finish function has only one parameter, the **result**. The ApiListCallback´s finish function also have the result parameter, but there are also a **cursor** and **hasMore** parameter. This two parameter are needed for handling paging.

In both Interfaces the error function has a list of errors as parameter. These errors are from type [morpheus error](https://github.com/xamoom/Morpheus/blob/master/morpheus/src/main/java/at/rags/morpheus/Error.java).

## Make your first call

Now its time to make your first call. In this example we simply load the System using our API key.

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