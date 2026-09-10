* Lazy layouts only create items that are currently visible on the screen
   * new items are created and old items are removed from memory
* LazyVerticalGrid example:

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