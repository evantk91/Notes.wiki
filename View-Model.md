* Business logic state holder
* **ViewModelStore** - stores view model and owned by activity
* **ViewModelProvider** - used to construct view models
* view models are created **lazily** - only created on first access
* expose state using **liveData** or **StateFlow**
* Live Data
   * lifecycle aware data