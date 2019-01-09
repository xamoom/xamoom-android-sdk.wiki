In this guide you will learn about all the different ways of loading pages like getting a page with a given id, by tags, by location or beacon. All following API calls are defined in [EnduserApi](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/EnduserApi.java).

It does not matter what call you are using, there are a few important parameters which you can use in all of them. 

# Reason
This parameter specifies why a content will be loaded and is primary used to get better statistics on the xamoom dashboard. Possible use cases are, when a content is loaded after clicking a notification (opening rate) or if a content will be show because a user is near an iBeacon. It is very important to always send the right reason in the right case. All possible reasons are listed in [ContentReason](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/ContentReason.java)

# Options
This is currently only used to specify if the call should write statistics or not. See -> [ContentFlags](https://github.com/xamoom/xamoom-android-sdk/blob/master/xamoomsdk/src/main/java/com/xamoom/android/xamoomsdk/Enums/ContentFlags.java). 