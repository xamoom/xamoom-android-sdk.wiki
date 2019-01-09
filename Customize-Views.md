First of all you have to understand how the background logic of our SDK handles the different blockTypes for showing the correct view. For handling each type the [ContentBlockAdapter](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/Adapters/ContentBlockAdapter.java), the [AdapterDelegatesManager](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/Adapters/AdapterDelegatesManager.java) and the [AdapterDelegate](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/Adapters/AdapterDelegate.java) class is used. In the [onCreateViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/Adapters/AdapterDelegatesManager.java) function of AdaptersDelegateManager the correct AdapterDelegate for the given blockType will be set. With this AdapterDelegate the correct ViewHolder class can be called and so the correct view for the given blockType will be shown.

For creating a custom view for any blockType, follow the following step by step guide.

## 1. Create a CustomViewHolder
First of all you have to create your custom viewHolder by extending RecyclerView.ViewHolder. In this class define a function where the lay outing of your custom view should happen, like setupContentBlock(). Also create a layout resource file with your custom UI elements. You can also implement a function for setting a custom style to your view.

```kotlin
class CustomContentBlock0ViewHolder(var view: View) : RecyclerView.ViewHolder(view){

    fun setupContentBlock(contetnBlock: ContentBlock, offline: Boolean) {
        // UI logic here
    }

    fun setStyle(style: Style?) {
        // style your view here
    }
}
``` 

## 2. Create custom ContentBlockAdapter
Create a CustomContentBlockAdapter class and implement the AdapterDelegate<List<ContentBlock>> and it's methods. In **onCreateViewHolder** inflate your custom view and return your CustomContentBlockViewHolder. In **onBindViewHolder** create your CustomContentBlockViewHolder and call any function you defined in it, like **setupContentBlock** or **setStyle**. The **isForViewType** should return true if the given contentBlock´s blockType is equal to your custom contentBlock type. 

```kotlin
class CustomContentBlock0Adapter : AdapterDelegate<List<ContentBlock>> {

    override fun isForViewType(items: List<ContentBlock>, position: Int): Boolean {
        val contentBlock = items[0]
        return contentBlock.blockType == 0
    }

    override fun onCreateViewHolder(parent: ViewGroup?, fragment: Fragment?, enduserApi: EnduserApi?, 
                                    youtubeApiKey: String?, bitmapCache: LruCache<*, *>?, 
                                    contentCache: LruCache<*, *>?, showContentLinks: Boolean, 
                                    listManager: ListManager?, 
                                    adapterDelegatesManager: AdapterDelegatesManager<*>?, 
                                    onContentBlock3ViewHolderInteractionListener: ContentBlock3ViewHolder.OnContentBlock3ViewHolderInteractionListener?,
                                    onXamoomContentFragmentInteractionListener: XamoomContentFragment.OnXamoomContentFragmentInteractionListener?): RecyclerView.ViewHolder {
        val view = LayoutInflater.from(parent!!.context)
                .inflate(R.layout.custom_content_block_6_view_holder, parent, false)
        return CustomContentBlock0ViewHolder(view)
    }

    override fun onBindViewHolder(items: List<ContentBlock>, position: Int, holder: RecyclerView.ViewHolder, style: Style?, offline: Boolean) {
        val cb = items[position]
        val newHolder = holder as CustomContentBlock0ViewHolder
        newHolder.setStyle(style)
        newHolder.setupContentBlock(cb, offline)
    }
}
```

## 3. Register your custom Adapter
Finally you have to register your custom Adapter in XamoomContentFragment. For this add the adapter as delegate to the fragments ContentBlockAdapter.

```kotlin
xamoomFragment.contentBlockAdapter.delegatesManager.addDelegate(0, CustomContentBlock0Adapter())
```

**Note:** In addDelegate you have to set the correct blockType (0 in our case) for replacing the default adapter with your custom one.