* **Main thread** - primary path of execution, responsible for drawing interface and responding to user actions
   * If you assign long-running tasks to main thread, app freezes
   * this leads to ANRs and instant crashes (NetworkOnMainThreadException or IllegalStateException)

* **Background threads**
   * used for longer running memory intensive tasks 
   * background threads cannot directly update the UI
   * this leads to three challenges:
      * threads need manual cleanup
      * UI components destroyed before tasks finish
      * callback chains that make code hard to maintain

* **Kotlin Coroutines**
  * key features:
     * sequential code
     * lightweight tasks
     * suspended and resumed
     * structured concurrency - coroutine never outlives its scope, parent jobs can have child jobs
  * launched in **coroutine scope** built into activity and fragments
  * error is propagated to handle in one central place

* Implementation:
  * `viewModelScope.launch` to start coroutines
  * `withContext(Dispatchers.IO)` to perform network and database work
  * `async/await` is used to run multiple operations in parallel
  * `Job` reference is used for tracking and storing a coroutine
  * `ensureActive()` is used for cooperative cancellation and handling `CancellationExceptions`