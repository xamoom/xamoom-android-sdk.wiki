## Install xamoomSDK via gradle

To install the xamoomSDK insert in your `build.gradle`:

```java
compile 'com.xamoom.android:xamoomsdk:2.2.0'
```

## Setup xamoomSDK

Tell the `EnduserApi` to use your apikey.

```java
//one time via singleton
EnduserApi.getSharedInstance("api_key");

//every time when creating an instance
EnduserApi enduserApi = new EnduserApi("api_key");
```

## Make your first call

```java
//get a content with content_id
EnduserApi.getSharedInstance().getContent("content_id", new APICallback<Content, List<Error>>() {
            @Override
            public void finished(Content result) {
                Log.v("TAG", "Result:" + result)
            }

            @Override
            public void error(List<Error> error) {
                Log.e("TAG", "Error: " + error);
            }
        });
```

## Show the content

We created an easy way to display all different contentblocks, just use the 'XamoomContentFragment'.

```java
XamoomContentFragment contentFragment = XamoomContentFragment.newInstance("youtube_api_key");
contentFragment.setEnduserApi(EnduserApi.getSharedInstance());
contentFragment.setContent(result);
```
