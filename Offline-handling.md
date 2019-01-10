Since version 3.0.0 of the SDK you can also save data offline. We use our [FileManager](), [DownloadManager](), [OfflineStorageManager]() and [OfflineEnduserApi]() classes for saving and loading data offline. If you want to know how exactly the offline functionality works, its definitely worth to take a look at these classes.

In the SDK there are two different kind of ways to store data offline. You are able to store files (like Images or Videos) offline or you can store [Content]() offline.
	
## Offline file

If you want to store a contents image offline, you have to use the FileManager and the DownloadManager classes. 

### Save files
First you have to create an instance of the FileManager, wich is needed to create the DownloadManager. The DownloadManager will save the data to the FileManager when any "save" function will be called.

```kotlin
val fileManager = FileManager(applicationContext)
val downloadManager = DownloadManager(fileManager)

val listener = object : DownloadManager.OnDownloadManagerCompleted {
   override fun completed(urlString: String?) {
      print("Saved $urlString successfully")
   }

   override fun failed(urlString: String?, downloadError: DownloadError?) {
      print("Failed to save $urlString")
   }
}

try { 
   downloadManager.saveFileFromUrl(URL(content.publicImageUrl), false, listener)
} catch (e: MalformedURLException) {
   e.printStackTrace()
}
```

When calling **saveFileFromUrl** the DownloadManager will start downloading the related image for the given url. After the download succeeded, the image will be stored in the FileManager with the given url. 
	
### Load files
If you want to load your stored data you have to call the **getFile** function of the FileManager.

```kotlin
val fileManager = FileManager.getInstance(context)
val imageUrl = content.publicImageUrl
val data = fileManager.getFile(imageUrl)
```

### Delete files

You are also able to delete stored files by calling **deleteFile** from FileManger class.

```kotlin
fileManager.deleteFile("url")
```

## Offline content

If you want to store a whole content you have to set EnduserApi´s offline parameter to true.

```kotlin
enduserApi.isOffline = true
```

### Save content 
When you want to store a whole content, you only have to create an instance of OfflineStorageManager. This will handle the DownloadManager logic automatically for you.

```kotlin
val offlineStorageManager = OfflineStorageManager.getInstance(applicationContext)
val listener = object : DownloadManager.OnDownloadManagerCompleted {
   override fun completed(urlString: String?) {
      print("Saved $urlString successfully")
   }

   override fun failed(urlString: String?, downloadError: DownloadError?) {
      print("Failed to save $urlString")
   }
}
offlineStorageManager.saveContent(content, false, listener)
```

### Load content
By setting the offline flag to true, every call from EnduserApi will return the offline stored objects. For loading a saved content just call **getContent** from EnduserApi.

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

### Delete content
You are also able to delete a saved content by calling **deleteContent** from OfflineStorageManager class.

```kotlin
offlineStorageManager.deleteContent(content.id)
```