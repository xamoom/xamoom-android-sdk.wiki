For showing a page properly you need to know how to load a page and how API Calls work in the SDK, if you have not read [Load pages](https://github.com/xamoom/xamoom-android-sdk/wiki/Load-Pages) and [API Calls](https://github.com/xamoom/xamoom-android-sdk/wiki/API-Calls) you should do this before going on. 

Every content object contains [contentBlocks](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/Content.java#L39). This is a list of [ContentBlock](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/ContentBlock.java). The ContentBlock class can hold any attribute which can be set in the CMS, but the most important attirbute is [blockType](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/ContentBlock.java#L25). In our SDK we implemented a single ContentBlockViewHolder and a single ContentBlockAdapter for each blockType. 

## Preperations

First of all you have to implement a Fragment, which inherits from **android.support.v4.app.Fragment**. In the layout resource file of the fragment add a **FrameLayout**. This FrameLayout will be the container where the loaded content will be shown in.

Also create an instance of your Fragment in the companion object of the fragment, which holds a **Content** and an **EnduserApi**.

```kotlin
class YourFragment: Fragment() {
   private lateinit var content: Content
   private lateinit var enduserApi: EnduserApi

   override fun onCreateView(inflater: LayoutInflater?, container: ViewGroup?, savedInstanceState: Bundle?): View {
      return inflater!!.inflate(R.layout.fragment_main, container, false)
    }

   companion object {
      fun newInstance(content: Content, enduserApi: EnduserApi): YourFragment {
         val fragment = YourFragment()
         fragment.content = content
         fragment.enduserApi = enduserApi
         return fragment
       }
    }
}
```

## Show Content

To show your content, you have to load your content in your Activity. Now create your Fragment in the **finish** function of your call's ApiCallback.

```kotlin
override fun finished(result: List<Content>, cursor: String, hasMore: Boolean) {
   val fragment = MainFragment.newInstance(result[0], enduserApi)
   supportFragmentManager.beginTransaction().replace(R.id.frame_layout, fragment).commit()
}
```  

To show the loaded content in your Fragment, create a [XamoomContentFragment](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/XamoomContentFragment.java) instance and put this Fragment in your FrameLayout of the fragments layout resource file.

```kotlin
val xamoomFragment = XamoomContentFragment.newInstance("YoutubeApiKey")
xamoomFragment.enduserApi = enduserApi
xamoomFragment.setContent(content)
childFragmentManager.beginTransaction().replace(R.id.fragment_frame, xamoomFragment).commit()
```

## Custom Style
You are also be able to change the [Style](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/Style.java) by setting the [style](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/XamoomContentFragment.java#L81) property of the XamoomContentFragment.

```kotlin
xamoomFragment.setStyle(yourStyle)
```

To get your custom style call the **getStyle** function of the EnduserApi.

```kotlin
enduserApi.getStyle("systemID", object : APICallback<Style, List<Error>> {
   override fun finished(result: Style?) {
      yourStyle = result ?: return
   }

   override fun error(error: List<Error>?) {
      val errorList = error ?: return
      print("Error: ${errorList[0]}")
   }
})
```

## Map Customization
Since SDK version 3.11.4 you are able to style the ContentBlock9ViewHolder for your own. You can set a mapbox style string, the BottomSheets button background and title color when initializing the [XamoomContentFragment](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/XamoomContentFragment.java#L123)..

For this you have to use this constructor of XamoomContentFragment.
```kotlin
val fragment = XamoomContentFragment.newInstance("API_KEY", Globals.URL_SCHEME, Globals.BEACON_MAJOR.toString(),"mapboxStyleString", "hex-bg-color","hex-title-color")
```

Note: If you are not setting any custom mapbox style string "com.mapbox.mapboxsdk.maps.Style.MAPBOX_STREETS" will be set as default style. 

## Open URLs in your app

We also implemented the functionality for open urls with a given scheme in a WebView without leaving the app. For this follow [this](https://github.com/xamoom/xamoom-android-sdk/wiki/Open-URLs-without-leaving-the-app) guidelines.

## Google Maps Navigation type

You are also able to set the navigation type for Google Maps. Google Maps will automatically be opened when clicking on the "Navigation" FAB of the [bottom sheet behavior](https://github.com/xamoom/xamoom-android-sdk/blob/002186f414f3c8e5a0204be1923c3176d45b7ce9/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/Views/CustomMapView.kt#L16). For setting the navigation type following line is required.

```kotlin
val xamoomFragment = XamoomContentFragment.newInstance("API-KEY", urls, "", com.mapbox.mapboxsdk.maps.Style.LIGHT, "#ABCDEF", "#FEDCBA", "w")
```

Following navigation types are available:
* Walking = "w"
* Driving = "c"
* Bike = "b"

The default navigation type is Walking.

## Custom ContentBlockViewHolders
There are two different ways to customize the SDK´s ViewHolder. The first option is to implement your own ContentBlockAdapters and ViewHolders. This is recommended when you want to use a custom UI. For this way read in [this](https://github.com/xamoom/xamoom-android-sdk/wiki/Customize-Views) guide.
The second way is to use the default UI but set your custom coloring for them. This is described in [this](https://github.com/xamoom/xamoom-android-sdk/wiki/Custom-ContentBlockCells-Colors) topic.

