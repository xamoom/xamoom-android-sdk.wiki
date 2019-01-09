For showing a page properly you need to know how to load a page and how API Calls work in the SDK, if you have not read [Load pages](https://github.com/xamoom/xamoom-android-sdk/wiki/Load-Pages) and [API Calls](https://github.com/xamoom/xamoom-android-sdk/wiki/API-Calls) you should do this before going on. 

Every content object contains [contentBlocks](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/Content.java#L39). This is a list of [ContentBlock](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/ContentBlock.java). The ContentBlock class can hold any attribute which can be set in the CMS, but the most important attirbute is the [blockType](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Resource/ContentBlock.java#L25) parameter. In our SDK we implemented a single ContentBlockViewHolder and a single ContentBlockAdapter for each of the available block type. 

## Preperations

First of all you have to implement a Fragment, which inherit from **android.support.v4.app.Fragment**. In the layout resource file of the fragment add a **FrameLayout**. This FrameLayout will be the container where the loaded content will be shown later on.

Also define an instance of your Fragment in the companion object of the fragment, which get a **Content** and an **EnduserApi**.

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

To show your content in the earlier mentioned FrameLayout, you have to load your content in your Activity. After successfully load a content in any kind of way we described in [Load Pages](), you have to create your Fragment in the **finish** function of your calls ApiCallback.

```kotlin
override fun finished(result: List<Content>, cursor: String, hasMore: Boolean) {
   val fragment = MainFragment.newInstance(result[0], enduserApi)
   supportFragmentManager.beginTransaction().replace(R.id.frame_layout, fragment).commit()
}
```  

To show the loaded content in your Fragment, create a [XamoomContentFragment](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/XamoomContentFragment.java) instance and show this Fragment in your FrameLayout of the fragments layout resource file.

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

To get your custom style call the **getStyle** function of the EnduserApi class.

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

## Custom ContentBlockViewHolders
You can also customize how ContentBlocks look, by the following [Customize Views](https://github.com/xamoom/xamoom-android-sdk/wiki/Customize-Views) guide