There is also a way to set the coloring of the Sdk´s ContentBloockViewHolders for your own, without adding a custom Adapter or ViewHolder. You only have to override the styles of these ContentBlockViewHolders in the style.xml file.

## Usage

You are able to customize the SDK´s [AudioViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/ViewHolders/ContentBlock1ViewHolder.java), [LinkViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/ViewHolders/ContentBlock4ViewHolder.java), [EbookViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/ViewHolders/ContentBlock5ViewHolder.java) and the [DownloadViewHolder](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/ViewHolders/ContentBlock8ViewHolder.java).

```xml
    <style name="ContentBlocksTheme.AudioPlayer" parent="ContentBlocksTheme">
        <item name="android:background">@color/color_primary</item>
        <item name="android:textColor">@color/color_accent</item>
        <item name="audio_player_button_tint">@color/color_accent</item>
        <item name="audio_player_notification_background">@color/color_accent</item>
        <item name="audio_player_default_asset_drawable">@drawable/default_audioplayer_image</item>
    </style>

    <style name="ContentBlocksTheme.AudioPlayer.MovingBars">
        <item name="barColor">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Links" parent="ContentBlocksTheme">
        <item name="facebook_background_color">@color/color_primary</item>
        <item name="facebook_tint_color">@color/color_accent</item>
        <item name="twitter_background_color">@color/color_primary</item>
        <item name="twitter_tint_color">@color/color_accent</item>
        <item name="web_background_color">@color/color_primary</item>
        <item name="web_tint_color">@color/color_accent</item>
        <item name="shop_background_color">@color/color_primary</item>
        <item name="shop_tint_color">@color/color_accent</item>
        <item name="wikipedia_background_color">@color/color_primary</item>
        <item name="wikipedia_tint_color">@color/color_accent</item>
        <item name="linkedin_background_color">@color/color_primary</item>
        <item name="linkedin_tint_color">@color/color_accent</item>
        <item name="flickr_background_color">@color/color_primary</item>
        <item name="flickr_tint_color">@color/color_accent</item>
        <item name="soundcloud_background_color">@color/color_primary</item>
        <item name="soundcloud_tint_color">@color/color_accent</item>
        <item name="itunes_background_color">@color/color_primary</item>
        <item name="itunes_tint_color">@color/color_accent</item>
        <item name="youtube_background_color">@color/color_primary</item>
        <item name="youtube_tint_color">@color/color_accent</item>
        <item name="google_background_color">@color/color_primary</item>
        <item name="google_tint_color">@color/color_accent</item>
        <item name="phone_background_color">@color/color_primary</item>
        <item name="phone_tint_color">@color/color_accent</item>
        <item name="email_background_color">@color/color_primary</item>
        <item name="email_tint_color">@color/color_accent</item>
        <item name="spotify_background_color">@color/color_primary</item>
        <item name="spotify_tint_color">@color/color_accent</item>
        <item name="navigation_background_color">@color/color_primary</item>
        <item name="navigation_tint_color">@color/color_accent</item>
        <item name="apple_background_color">@color/color_primary</item>
        <item name="apple_tint_color">@color/color_accent</item>
        <item name="android_background_color">@color/color_primary</item>
        <item name="android_tint_color">@color/color_accent</item>
        <item name="windows_background_color">@color/color_primary</item>
        <item name="windows_tint_color">@color/color_accent</item>
        <item name="instagram_background_color">@color/color_primary</item>
        <item name="instagram_tint_color">@color/color_accent</item>
        <item name="default_background_color">@color/color_primary</item>
        <item name="default_tint_color">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Ebook" parent="ContentBlocksTheme">
        <item name="android:background">@color/color_primary</item>
        <item name="android:tint">@color/color_accent</item>
        <item name="android:textColor">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Download" parent="ContentBlocksTheme">
        <item name="calendar_background_color">@color/color_primary</item>
        <item name="calendar_tint_color">@color/color_accent</item>
        <item name="contact_background_color">@color/color_primary</item>
        <item name="contact_tint_color">@color/color_accent</item>
        <item name="gpx_background_color">@color/color_primary</item>
        <item name="gpx_tint_color">@color/color_accent </item>
        <item name="default_background_color">@color/color_primary</item>
        <item name="default_tint_color">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Title" parent="ContentBlocksTheme">
        <item name="android:textStyle">bold</item>
        <item name="android:textColor">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Text" parent="ContentBlocksTheme">
        <item name="android:textColor">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Content.Title" parent="ContentBlocksTheme">
        <item name="android:textColor">@color/color_accent</item>
    </style>

    <style name="ContentBlocksTheme.Event" parent="ContentBlocksTheme">
        <item name="event_calendar_background_color">@color/color_primary</item>
        <item name="event_calendar_tint_color">@color/color_accent </item>
        <item name="event_navigation_background_color">@color/color_primary</item>
        <item name="event_navigation_tint_color">@color/color_accent </item>
    </style>
```

## MapViewHolder 
It is also possible to set the colors for the MapViewHolder´s BottomSheet Button and FAB for your own. For this you have to set the colors as Hex-String when initializing the [XamoomContentFragment](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomcontentblocks/XamoomContentFragment.java#L123).

```kotlin
val colorPrimary = resources.getString(R.color.color_primary)
val fragment = XamoomContentFragment.newInstance("AIzaSyADQSCBFt8AMfN0mcs9mCXlvaV6VUd_L3E", Globals.URL_SCHEME, Globals.BEACON_MAJOR.toString(), null, colorPrimary, colorPrimary)
```

## XamoomContentWebViewActivity
Also you are able to style the navigation bar tint color in XamoomContentWebViewActivity. For this you have to set your app main colors (primary, primary_dark and accent) in the **ColorHelper** class. This class automatically checks your colors and set the *barFontColor** to black or white depending on your primary color.

```kotlin
ColorHelper.getInstance(context, R.color.color_primary, R.color.color_primary_dark, R.color.color_accent)
```

The best place to call this, is in the MainActivity class of your project. If you do not use this class the default tint color os white.