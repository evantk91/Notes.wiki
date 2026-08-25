* Fragments are sections of the screen with its own lifecycle
* Fragments are managed by the activity's fragment manager
* Fragment transactions - used to change a fragment within an activity

   ```
   supportFragmentManager.beginTransaction()
    .replace(R.id.fragmentContainer, ArticleDetailFragment())
    .addToBackStack(null)
    .commit()
   ```