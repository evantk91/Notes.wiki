* Efficient lists save system resources, prevent visual glitches, and deliver the smooth, instant interactions that modern users expect
* **Recycler view**
   * reuses views instead of creating a brand new view for every row on screen
   * the **adapter** creates row views, binds data into them, and recycles those view objects as you scroll
   * the adapter has three methods:
      * **onCreateViewHolder** - inflates the item layout and returns a view holder
      * **onBindViewHolder** - populates view holder with data for a given position
      * **getItemCount** - returns the size of the backing list
   * basic adapter pattern stores a mutable list and exposes a method that replaces the list and calls notifyDataSetChanged
   * this can be expensive at runtime as it replaces every visible item
   * **ListAdapter** solves this issue by using **DiffUtil.ItemCallback**
      * DiffUtil.ItemCallback implements a comparison function that compares the old and new items
      * ListAdapter internally runs the calculation on a background thread
      * when **submitList** is called with a new list, the adapter computes the minimum number of insertions, removals and changes needed to transform the old list to the new list and displatches only the targeted updates on the main thread
      * this avoids the full redraw of the visible items
-------------------------------
* **Compose Lists**
   * declarative approach
   * **lazy**
      * only items currently visible are composed
      * performant for large datasets
   * **LazyColumn** and **LazyRow**
      * LazyColumn for vertically scrolling list
      * LazyRow for horizontally scrolling list
      * automatically manages view recycling, track visible items, handles item diffing, and provides overscroll effects
   * less boilerplate code
     * state is the core mechanism used to trigger UI updates
   * the lazy component actively observes the state and **recomposes**
   * implementation:
     * Defining content - use items to generate a list from a dataset

        ```
        LazyColumn {
           items(myDataset) { item ->
              ItemComposable(data = item)
           }
        }
        ```
     * Optimizing performance - provides a stable unique key for each item to allow for tracking recompositions

        ```
        LazyColumn {
           items(
              items = myDataset,
              key = { item -> item.id }
           ) { item ->
              ItemComposable(data = item)
           }
        }
        ```
