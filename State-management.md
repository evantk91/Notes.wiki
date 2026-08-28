* Remote vs Local state
   * **Remote state** - data originating outside application
      * asynchronous
      * shared
      * cached
      * remote data ages
   * **Local state** - completely lives in application
      * synchronous
      * predictable
      * fast
* Proper state management is about categorizing an app's memory and selecting the most efficient preservation method
* Two types of state
   * Application state - source of truth for the app
   * UI state - transient and governed by UI logic
* Three tiers of state lifetime
   * ephemeral
   * configuration-aware
   * persistent
* **State hoisting** - elevating state to a common ancestor like a view model
   * only state that needs to be shared or needs to outlive component should be hoisted
* **SaveStateHandle** - extends view model to survive process death
   * automatically serializes map when application stops and restores it upon recreation
* Selecting the right mechanism
   1. **Does it need to survive navigation?** if no local component state
   2. **Does it need to survive rotation?** if yes, use view model
   3. **Does it need to survive system-initiated process death?** Use SavedStateHandle
   4. **Does it need to survive explicit user dismissal?** Use persistant storage

------------------------------
SavedStateHandle implementation:

* "Dont keep activities" option in developer options - triggers process death
* **Parcelize** annotation

   ```
   @Parcelize data class Movie(
     val id: Int,
     val title: String,
     val watched: Boolean = false
   ) : Parcelable
   ```
* **SaveStateHandle** is pass into the view model and the state is pulled from the savedStateHandle

   ```
   class MovieViewModel(private val savedStateHandle: SavedStateHandle) : ViewModel() {

      private val defaultMovies = listOf(
         Movie(id = 1, title = "The Shawshank Redemption", watched = false)
      )

      val movies: LiveData<List<Movie>> = savedStateHandle.getLiveData("movies", defaultMovies)
      ...
   }
   ```
* we save values to the savedStateHandle using 

   ```
   savedStateHandle["movies"]
   ```

* Use the viewModels delegate which automatically provides SaveStateHandle to view model constructor

   ```
   private val viewModel: MovieViewModel by viewModels()
   ```