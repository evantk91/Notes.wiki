* View model should only be responsible for holding and exposing UI-related state
* **Single responsibility principle** - class should only have one reason to change
* **Repository**
   * single entry point for all data operations
   * clean API for the rest of the app
   * decides the source of truth
* Strategies:
   * **network-first strategy**
      * repository fetches fresh data from the network
      * repository saves to a local database
      * UI observes local database
   * **cache-first strategy**
      * repository checks local database and serves to the UI
      * repository then fetches fresh data from the network
* **Interface** - defines what a repository can do but not how it does it
   * View model depends on the interface rather than the repository itself
   * this allows interchangeability and easier testing
* All data operations on the repository should be **main-thread** safe
   * dispatch heavy workload tasks to background threads using coroutines 