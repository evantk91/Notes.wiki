* View model should only be responsible for holding and exposing UI-related state
* **Single responsibility principle** - class should only have one reason to change
* **Repository**
   * single entry point for all data operations
   * clean API for the rest of the app
   * decides the source of truth
* Strategies:
   * **network-first strategy**
      * repository saves to a local database
      * UI observes local database
   * **cache-first strategy**
      * repository checks local database and serves to the UI
      * repository then fetches fresh data from the network