#### Setup Push

1. Enable FCM [Firebase Console](https://accounts.google.com/signin/v2/sl/pwd?passive=1209600&osid=1&continue=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&followup=https%3A%2F%2Fconsole.firebase.google.com%2Fu%2F0%2F&authuser=0&flowName=GlifWebSignIn&flowEntry=ServiceLogin)
2. Create an App if you don't have one
3. In the Settings copy & save the `Firebase Cloud Messaging Token` and `Sender ID`
4. Send this data to us

#### Setup Notifications

1. Add our provided APPID & your Firebase App Project id to your `AndroidManifest.xml`

  **HINT:** The `PW_PROJECT_ID` must start with an **A**.

  ```xml
  <meta-data android:name="PW_APPID" android:value="XXXXX-XXXXX" />
  <meta-data android:name="PW_PROJECT_ID" android:value="A123456789012" />
  ```
2. Extend your `MainActivity` with the `XamoomPushActivity`


Now your app will automatically show push notifications and open your app if you click your application.

#### Custom Notification Factory

You can also change the default notification displayed by our SDK.

1. Create a new class and extend the `XamoomNotificationFactory`
2. Register the custom factory in your MainActivity
  ```java
  registerNotificationFactory(new CustomNotification());
  ```
3. Override the `onGenerateNotification` method
4. Create your notification and return it

#### Custom Notification Handler

You can change what happens, when your user clicks the notification.

1. Create new class and extend `BroadcastReceiver`
2. Add the receiver to your `AndroidManifest.xml`
  ```xml
  <receiver android:name=".NotificationHandler">
      <intent-filter>
          <action android:name="XAMOOM_PUSH_HANDLER"></action>
      </intent-filter>
      </receiver>
  <meta-data android:name="XAMOOM_PUSH_HANDLE" android:value="NotificationHandler"/>
  ```
3. The intent extras will contain a xamoom contentId
  ```
  String contentId = intent.getExtras().getString(XamoomPushActivity.CONTENT_ID_NAME)
  ```
4. Start whatever Activity you like