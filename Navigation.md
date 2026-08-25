* Actvities communicate through intents
* **intent** - describes an action
* two types:
   * explicit intent - specific, used for internal navigation ie `val intent = Intent(this, DetailsActivity::class.java)`
   * implicit intent - describes an action

      ```
      val intent = Intent(Intent.ACTION_VIEW)
      intent.data = Uri.parse("https://developer.android.com")
      startActivity(intent)
      ```

* intents allow applications  to be secure, loosely connected, and replaceable
* **back stack** - stack of app screens, new screen gets placed at the top of the stack
* **task** contains
   * back stack
   * ordered history of screens
* back vs Up
   * back - follows user history
   * up - navigates to the logical parent
* deep linking
   * opens specific screen directly
   * define deep links in manifest using an intent filter
   
      ```
      <activity android:name=".ProductActivity">
         <intent-filter>
            <action android:name="android.intent.action.VIEW" />

            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />

            <data
               android:scheme="https"
               android:host="www.myshop.com"
               android:pathPrefix="/product" />
         </intent-filter>
      </activity>
      ```

   * this is where up is useful
      * there may be no back history
      * up allows for the user to return to the parent