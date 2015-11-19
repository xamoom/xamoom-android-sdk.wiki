# Create a new Android Project

# Installation
[ ![Download](https://api.bintray.com/packages/xamoom/maven/xamoom-android-sdk/images/download.svg) ](https://bintray.com/xamoom/maven/xamoom-android-sdk/_latestVersion)
## Installation with Gradle

Add in your Gradle in dependencies

    compile 'com.xamoom.android:xamoom-android-sdk:1.0.0'

# Usage

## Setup XamoomEnduserApi

Add internet permission to your manifest.

    <uses-permission android:name="android.permission.INTERNET"/>

## Make your first call

Grab a contentId from your [xamoom-system](https://xamoom.net/) (open a page and copy id from url) and make your first call like this:

```java
XamoomEndUserApi.getInstance(this.getApplicationContext(), API_KEY).getContentbyId(mContentId, false, false, null, true, false, new APICallback<ContentById>() {
            @Override
            public void finished(ContentById contentById) {
                Log.v(LOG_TAG, "Works: " + contentById.getContent().getTitle());
            }

            @Override
            public void error(RetrofitError retrofitError) {
                Log.v(LOG_TAG, "Error: " + retrofitError.getMessage());
            }
        });
```

# Install xamoomcontentblocks
[ ![Download](https://api.bintray.com/packages/xamoom/maven/xamoomcontentblocks/images/download.svg) ](https://bintray.com/xamoom/maven/xamoomcontentblocks/_latestVersion)
## Installation with Gradle

Add in your Gradle in dependencies

    compile 'com.xamoom.android:xamoomcontentblocks:1.0.0'

## Add Google Maps ApiKey

Get an apiKey and set it up like in the [google docs](https://developers.google.com/maps/documentation/android/signup).

## Get location permission

XamoomContentFragment needs the location [runtime permission](http://developer.android.com/training/permissions/requesting.html).

```java
// Here, thisActivity is the current activity
if (ContextCompat.checkSelfPermission(thisActivity,
                Manifest.permission.ACCESS_FINE_LOCATION)
        != PackageManager.PERMISSION_GRANTED) {

    // Should we show an explanation?
    if (ActivityCompat.shouldShowRequestPermissionRationale(thisActivity,
            Manifest.permission.ACCESS_FINE_LOCATION)) {
        // Show an expanation to the user *asynchronously* -- don't block
    } else {
        ActivityCompat.requestPermissions(thisActivity,
                new String[]{Manifest.permission.ACCESS_FINE_LOCATION},
                LOCATION_PERMISSION_CODE);
    }
}
```

## Use the XamoomContentFragment

After setting everything up you can use the XamoomContentFragment to display content.

### Display with contentId

```java
XamoomContentFragment xamoomFragment = XamoomContentFragment.newInstance(mLinkColor, API_KEY); //create new instance
xamoomFragment.setContentId(mContentId); //set contentId
getSupportFragmentManager().beginTransaction().replace(R.id.contentFrameLayout, xamoomFragment).commit(); //replace with xamoomFragment
```

### Display with locationIdentifier

```java
XamoomContentFragment xamoomFragment = XamoomContentFragment.newInstance(mLinkColor, API_KEY); //create new instance
xamoomFragment.setLocationIdentifier(mLocationIdentifier); //set locationIdentifier
getSupportFragmentManager().beginTransaction().replace(R.id.contentFrameLayout, xamoomFragment).commit(); //replace with xamoomFragment
```

### Display with content

```java
//load content
XamoomEndUserApi.getInstance(this.getApplicationContext(), API_KEY).getContentbyIdFull(mContentId, false, false, null, true, new APICallback<ContentById>() {
            @Override
            public void finished(ContentById contentById) {
                Log.v(LOG_TAG, "Works: " + contentById.getContent().getTitle());

                //display content
                XamoomContentFragment xamoomFragment = XamoomContentFragment.newInstance(mLinkColor, API_KEY); //create new instance
                xamoomFragment.setContent(contentById.getContent()); //set content
                getSupportFragmentManager().beginTransaction().replace(R.id.contentFrameLayout, xamoomFragment).commit(); //replace with xamoomFragment
            }

            @Override
            public void error(RetrofitError retrofitError) {
                Log.v(LOG_TAG, "Error: " + retrofitError.getMessage());
            }
        });
```

### Settings

#### Load full content

When you use a contentId or locationIdentifier, it won't load the full content except you set this true:
```java
xamoomFragment.setLoadFullContent(true);
```
In our backend, you can check the "Unsync" checkbox on every contentBlock. Unsynced contentBlocks won't be transmitted, except you ask for it.

#### Include all StoreLinks

If there are "StoreLinks" link contentBlocks entered in the backend, we will filter them according to the mobile system. That means, Android systems will only get Playstore links. iOS systems will only get Appstore links. 
You can disable this by setting:

```java
xamoomFragment.setIsStoreLinksActivated(true);
```