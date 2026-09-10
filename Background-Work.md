* Some tasks may take a long time and need to be guaranteed
* Background tasks fall into three categories
   * immediate
   * long running - music playback or navigation
   * deferrable - happens eventually but not right now
* **WorkManager**
   * jetpack library offering guaranteed execution
   * scheduled work runs even if the user exits the app or the device restarts
* **Constraints** allow system to smart schedule such as when phone is connected to wifi
* WorkManager has three pieces
   * **Worker** - class whose doWork holds the logic
   * **WorkRequest** - defines how and when
   * **WorkManager** - service that schedules the work
* Work moves through states: enqueued -> running -> success, failure or retry
-------------------------------------
Implementation:
