Since SDK version 3.11.4 it is possible to handle password protected pages with EnduserApi calls. To use password protection, you have to set one for a specific page in the CMS. 
The password logic works automatically when loading a page with an **ID** or with a **locationIdentifier**. To send the password with the page request we extended these calls with the optional "password" field. 

## EnduserApi functions
As mentioned all functions handles the password protection for their own, when loading a single page per ID or locationIdentifier. 

* [Page per ID](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java#L275)
* [Page per locationIdentifier](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java#L428)

To handle the new password function we als implemented a new [ApiCallback](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/APIPasswordCallback.java#L3) interface, which also has the specific function to handle the passwordRequired case.

## Usage
First of all you should request every content with **null** as password, because if there was a password set, the callback will trigger the passwordRequested function.

As mentioned earlier the EnduserApi functions handle this automatically and will trigger passwordRequested if a password is set, finished if the content was loaded successfully and error if any error occurred.

```kotlin
val passwordCallback = object : APIPasswordCallback<Content, List<Error>> {
  override fun finished(result: Content) {
    // Successfully loaded the content.
  }

  override fun error(error: List<Error>) {
    // If you entered the password wrong for three times you will end up here.
  }

  override fun passwordRequested() {
    // If a password was set for this content you will end up here.
    // Make a new api call here and set the required password, e.g. AlertDialog
  }
}

enduserApi.getContent(contentId, null, reason, null, passwordCallback)
```

This functions also handle the amount of tries for its own. You have three tries to send the correct password and every time the passwordRequired function will be triggered. But if all three tries are wrong you have a 15 minute cool down time for this page. 

## Handle wrong password enters

If you entered the password wrong for three times, the SDK will automatically load a page with **x-forbidden** as tag. If no page was found with this tag, the error function get triggered and the given error has the error code 92. So you can handle this error for your own.

```kotlin
val passwordCallback = object : APIPasswordCallback<Content, List<Error>> {
  override fun finished(result: Content) {
    // Successfully loaded the content.
  }

  override fun error(error: List<Error>) {
    if (error.getCode().equals("92") && error.getStatus().equals("404")) {
      // Handle the error handling here.
    }
  }

  override fun passwordRequested() {
    // If a password was set for this content you will end up here.
    // Make a new api call here and set the required password, e.g. AlertDialog
  }
}

enduserApi.getContent(contentId, null, reason, null, passwordCallback)
```