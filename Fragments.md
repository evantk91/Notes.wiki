* Fragments are sections of the screen with its own lifecycle
* Fragments are managed by the activity's fragment manager
* Fragment transactions - used to change a fragment within an activity

   ```
   supportFragmentManager.beginTransaction()
    .replace(R.id.fragmentContainer, ArticleDetailFragment())
    .addToBackStack(null)
    .commit()
   ```
* Fragments have two lifecycles
   * Fragment lifecycle
   * View lifecycle
-------------------------------------
* Lifecycle:
   * **onAttach** - attached to its activity
   * **onCreate** - fragment is created
      * initialize non-UI data
      * reading arguments
      * setting up ViewModels
   * **onCreateView** - inflation happens
   * **onViewCreated** - view exists
      * attach listeners
      * setup adapters
      * connect UI to logic
      * observe LiveData
   * **onStart** - fragment becomes visible
      * starting animations
      * starting lightweight processes
   * **onResume** - fragment is interactive
      * starting things that require focus
      * resuming paused operations
   * **onPause** - fragment losing focus
      * pausing animations
      * saving temporary state
   * **onStop** - fragment no longer visible
      * release heavier resources
   * **onDestroyView** - fragment exists but view is destroyed
      * clear view references
      * avoid memory leaks
   * **onDestroy** - fragment is destroyed
      * clean up non-UI resources
   * **onDetach** - fragment no longer attached
      * final cleanup