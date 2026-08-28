* Business logic state holder
* **ViewModelStore** - stores view model and owned by activity
* **ViewModelProvider** - used to construct view models
* view models are created **lazily** - only created on first access
* expose state using **liveData** or **StateFlow**
* Live Data
   * lifecycle aware data
   * makes state observable
   * activity subscribes once and receives every future update automatically
   * note: **LiveData.map** transforms the whole emitted value into another value

      ```
      val totalTaskCount: LiveData<Int> = _tasks.map { it.size }
      val completedTaskCount: LiveData<Int> = _tasks.map { it.count { task -> task.completed } }
      ```
