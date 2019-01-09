All xamoom APIs follow the json:api convetions. These shared conventions, increase productivity, take advantage of generalized tooling. Before getting started with our API you should inform yourself about these conventions at [jsonapi.org](http://jsonapi.org/).
After you've done that keep on reading of how the [xamoom API](https://github.com/xamoom/xamoom.github.io/wiki/Overall-API-concepts) is structured and how we implemented these conventions for different use cases. 

If you finished reading in our API concepts, its time to learn how to use the [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java) and how to handle calls to our backend.

## Make your first call

```kotlin
val enduserApi = EnduserApi("API_KEY", this)
enduserApi.getContentsByTags(tags, 1, null, null, object : APIListCallback<List<Content>, List<Error>> {
   override fun finished(result: List<Content>, cursor: String, hasMore: Boolean) {
      print("Content successfully")
   }

   override fun error(error: List<Error>) {
      print("Content error")
   }
})
```

EnduserApi functions, handle the api call results with completions. These completions always have a result, an error and additional parameters in multiple cases. All of them are optional, so please implement a null check to avoid NullPointerExceptions.

## Never hardcode ids!

**This is very important!** Never ever hardcode any Id in your application. Not even the one of your system. Always use your API key to get your system, without id and from there on use the relationships to get objects like Style or Settings. Also never hardcode Content Ids, always query for them by tags or use location identifiers to get content that is connected to a place or object. This will make your life a lot easier and it makes your solution a lot more flexible.

For a more details read the [API Model Specification](https://github.com/xamoom/xamoom.github.io/wiki/API-Model-Specifications).

## Next Steps
* [Working with Pages](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-pages)
* [Working with Spots](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-spots)