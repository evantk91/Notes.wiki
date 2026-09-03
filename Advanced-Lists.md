* Efficient lists save system resources, prevent visual glitches, and deliver the smooth, instant interactions that modern users expect
* **Recycler view**
   * reuses views instead of creating a brand new view for every row on screen
   * the **adapter** creates row views, binds data into them, and recycles those view objects as you scroll
   * the adapter has three methods:
      * **onCreateViewHolder** - inflates the item layout and returns a view holder
      * **onBindViewHolder** - populates view holder with data for a given position
      * **getItemCount** - returns the size of the backing list
   * 