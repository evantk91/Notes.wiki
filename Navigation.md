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