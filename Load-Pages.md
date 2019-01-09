In this guide you will learn about all the different ways of loading pages like getting a page with a given id, by tags, by location or beacon. All following API calls are defined in [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java).

It does not matter what call you are using, there are a few important parameters which you can use in all of them. 

# Reason
This parameter specifies why a content will be loaded and is primary used to get better statistics on the xamoom dashboard. Possible use cases are, when a content is loaded after clicking a notification (opening rate) or if a content will be show because a user is near an iBeacon. It is very important to always send the right reason in the right case. All possible reasons are listed in [ContentReason](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/ContentReason.java)

# Options
This is currently only used to specify if the call should write statistics or not. See -> [ContentFlags](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/ContentFlags.java). 

# Content by id

Will return the content item with the given Id.

```kotlin
enduserApi.getContent("contentID", object : APICallback<Content, List<Error>> {
   override fun finished(result: Content?) {
      val content = result ?: return
      print("Content: ${content.title}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

# Content by location identifier

Another way to get a content is to call the getContentByLocationIdentifier function of EnduserApi. You will call this function after scanning a QR code or a NFC Tag. How to get the location identifier in this two cases, is described [here](https://github.com/xamoom/xamoom.github.io/wiki/Core-Concepts#access-interfaces-markers-spots--how-to-find-the-right-content)

```kotlin
enduserApi.getContentByLocationIdentifier("locationIdentifier", object : APICallback<Content, List<Error>> {
   override fun finished(result: Content?) {
      val content = result ?: return
      print("Content: ${content.title}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

# Content by Beacon Id

One SDK function is to load a content for a ranged beacon. All you need is your beacon's MAJOR ID and the MINOR ID. 

```kotlin
enduserApi.getContentByBeacon(MAJOR, MINOR, object : APICallback<Content, List<Error>> {
   override fun finished(result: Content?) {
      val content = result ?: return
      print("Content: ${content.title}")
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

# Query Content

The SDK also implements calls for loading a list of content items. The result of these calls includes a list of Content, a flag "hasMore", a String "cursor" and an Error. 

## Filter
When you are calling a function, for loading a list of content items you are also able to filter the result with setting the filter parameter. For this you are using the [Filter](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Filter.java) class. There you can set up to five different filter options. These options are:
* name (Fulltext Query)
* ArrayList of tags (treated as OR)
* from Date (Event Package)
* to Date (Event Package)
* A Spot Id (Event Package)

## Sort
You can define the ordering, ascending or decending. You can also specify the attribute that should be used to sort the list. All available sorting options are listed in [ContentSortFlags](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/ContentSortFlags.java).

## Content items by tags

In this example we load all content items that have the tag "start". 

```kotlin
val tags = mutableListOf("start") 
enduserApi.getContentsByTags(tags, 100, null, null, object : APIListCallback<List<Content>, List<Error>> {
   override fun finished(result: List<Content>, cursor: String, hasMore: Boolean) {
      print("Content size: ${result.size}")
   }

   override fun error(error: List<Error>) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

## Content items by name

You can also load content items with a String as part of their name. This example will return content items with "brand name" as part of their name.

```swift
enduserApi.searchContentsByName("brand name", 100, null, null, object : APIListCallback<List<Content>, List<Error>> {
   override fun finished(result: List<Content>, cursor: String, hasMore: Boolean) {
      print("Content size: ${result.size}")
   }

   override fun error(error: List<Error>) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

## Content items by location

If you need to get all content items, bound to Spots within 40 meter around a given location, you can call this function of EnduserApi. You only have to set the location and will get a list of Content around the user's location.

```kotlin
enduserApi.getContentsByLocation(location, 100, null, null, object : APIListCallback<List<Content>, List<Error>> {
   override fun finished(result: List<Content>, cursor: String, hasMore: Boolean) {
      print("Content size: ${result.size}")
   }

   override fun error(error: List<Error>) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```
