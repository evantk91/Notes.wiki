* Lazy layouts only create items that are currently visible on the screen
   * new items are created and old items are removed from memory
* **LazyVerticalGrid** example:

   ```
   @Composable
   fun MediaGalleryScreen(items: List<MediaItem>) {
      LazyVerticalGrid(
         columns = GridCells.Adaptive(minSize = 120.dp),
         contentPadding = PaddingValues(8.dp),
         horizontalArrangement = Arrangement.spacedBy(8.dp),
         verticalArrangement = Arrangement.spacedBy(8.dp)
      ) {
         items(
            items = items,
            key = { media -> media.id }
         ) { mediaItem ->
            GalleryCard(item = mediaItem)
         }
      }
   }
   ```
   * columns decides how the grid is split
      * `GridCells.Fixed(count = 3)` - always shows exactly 3 columns
      * `GridCells.Adaptive(minSize = 120.dp)` - shows as many columns as fit
   * content padding adds space inside the grid
   * `items`
      * list of data
      * compose calls the lambda once for each item, creating a `GalleryCard` for each `MediaItem`
      * `key` tells comoose how to uniquely identify each item
         * without a key, compose uses the position of each item as its identity
         * _always_ use a key when you have a stable identifier

* Types of lazy layouts
   * `LazyColumn`
   * `LazyRow`
   * `LazyVerticalGrid`
   * `LazyHorizontalGrid`
   * `LazyVerticalStaggeredGrid` 