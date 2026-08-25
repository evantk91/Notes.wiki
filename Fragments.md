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
   1. onAttach - attached to its activity
   2. onCreate - fragment is created
      * initialize non-UI data
      * reading arguments
      * setting up ViewModels
   3. onCreateView - inflation happens
   4. onViewCreated - view exists
      * attach listeners
      * setup adapters
      * connect UI to logic
      * observe LiveData
   5. onStart - fragment becomes visible
      * starting animations
      * starting lightweight processes
   6. onResume - fragment is interactive
      * starting things that require focus
      * resuming paused operations
------------------------------------------------
* When leaving the screen
   7. onPause - fragment losing focus
      * pausing animations
      * saving temporary state
   8. onStop - fragment no longer visible
      * release heavier resources
   9. onDestroyView - fragment exists but view is destroyed
      * clear view references
      * avoid memory leaks
   10. onDestroy - fragment is destroyed
      * clean up non-UI resources
   11. onDetach - fragment no longer attached
      * final cleanup