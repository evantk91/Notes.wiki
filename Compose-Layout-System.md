* Compose gives three tools to arrange items on screen
   * Column
   * Row
   * Box
* Stack items vertically with a column

   ```
   @Composable
   fun DashboardScreen() {
      Column(modifier = Modifier.fillMaxSize()) {
         CustomToolbar()

         Column(
            modifier = Modifier.padding(16.dp).fillMaxSize(),
            verticalArrangement = Arrangement.spacedBy(16.dp)
         ) {
            StatusBanner()
            QuickActionGrid()
            TaskList(modifier = Modifier.weight(1f))
            NewTaskForm()
         }
      }
   }
   ```
   * `Modifier.fillMaxSize()` - tells Column to take up full width and full height of the screen
   * `Modifier.padding` - adds padding around all content
   * `verticalArrangement = Arrangement.spacedBy(16.dp)` - adds space between each child inside the Column
   * `weight(1f)` - take all remaining space inside the column

* Build toolbar using a Row

   ```
   @Composable
   fun CustomToolbar() {
      Row(
         modifier = Modifier.fillMaxWidth().padding(8.dp),
         verticalAlignment = Alignment.CenterVertically,
         horizontalArrangement = Arrangement.SpaceBetween
      ) {
         IconButton(onClick = { }) { / *Menu icon* / }

         Text(text = "Dashboard")

         IconButton(onClick = { }) { / *Profile icon* / }
      }
   }
   ```
* Using a box to layer items on top of each other

   ```
   @Composable
   fun StatusBanner() {
      Box(
         modifier = Modifier.fillMaxWidth().height(100.dp).padding(16.dp)
      ) {
         Icon(
            imageVector = Icons.Default.Info,
            contentDescription = null,
            modifier = Modifier.size(80.dp).align(Alignment.CenterEnd),
            tint = Color.White.copy(alpha = 0.3f)
         )

         Column(modifier = Modifier.align(Alignment.CenterStart)) {
            Text(text = "Welcome Back!")
            Text(text = "All systems operational")
         }
      }
   }
   ```
   * Inside a box you can plave items in nie different positions: `TopStart`, `TopCenter`, `TopEnd`, `CenterStart`, `Center`, `CenterEnd`, `BottomStart`, `BottomCenter`, `BottomEnd`