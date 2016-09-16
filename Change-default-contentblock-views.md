The `XamoomContentFragment` displays our content with the help of 9 different ContentBlockViewHolders. Follow the following steps to change one or more ContentBlocks to fit your design.

## 1. Create a CustomViewHolder

Create your CustomViewHolder by extending `RecyclerView.ViewHolder`.

## 2. Create custom ContentBlockAdapter

Create a customContentBlock class and implement the `AdapterDelegate<List<ContentBlock>>` and it's methods.
In `onCreateViewHolder` inflate your custom view.
In `onBindViewHolder` create your customContentBlockViewHolder and configure it.

```java
public class CustomContentblock6Adapter implements AdapterDelegate<List<ContentBlock>> {
    private static final int BLOCK_TYPE = 6;

    @Override
    public boolean isForViewType(@NonNull List<ContentBlock> items, int position) {
        ContentBlock cb = items.get(position);
        return cb.getBlockType() == BLOCK_TYPE;
    }

    @NonNull
    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, Fragment fragment, EnduserApi enduserApi, String youtubeApiKey, LruCache bitmapCache, LruCache contentCache, boolean showContentLinks, ContentBlock3ViewHolder.OnContentBlock3ViewHolderInteractionListener onContentBlock3ViewHolderInteractionListener, XamoomContentFragment.OnXamoomContentFragmentInteractionListener onXamoomContentFragmentInteractionListener) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.custom_content_block_6_view_holder, parent, false);
        return new CustomContentblock6ViewHolder(view, fragment.getContext(), enduserApi, contentCache,
                onXamoomContentFragmentInteractionListener);
    }

    @Override
    public void onBindViewHolder(@NonNull List<ContentBlock> items, int position, @NonNull RecyclerView.ViewHolder holder, Style style) {
        ContentBlock cb = items.get(position);
        CustomContentblock6ViewHolder newHolder = (CustomContentblock6ViewHolder) holder;
        newHolder.setStyle(style);
        newHolder.setupContentBlock(cb);
    }
}
```

## 3. Register your custom adapter

Call `mContentFragment.getContentBlockAdapter().getDelegatesManager().addDelegate(contentBlockId, adapter)`
with the right contentBlockId you want to replace and your customAdapter.

```java
mContentFragment = XamoomContentFragment.newInstance(Xamoom.YOUTUBE_KEY);
mContentFragment.getContentBlockAdapter().getDelegatesManager().addDelegate(6, new CustomContentblock6Adapter());
```