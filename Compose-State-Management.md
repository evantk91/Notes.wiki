* **Recompostion** - automatically updates screen when state changes
* **State hoisting** - move state up to the parent component and pass state down to the children

   ```
   @Composable
   fun FocusDashboardScreen(modifier: Modifier = Modifier) {
      var isFocusModeEnabled by remember { mutableStateOf(false) }
      var sessionsCompleted by remember { mutableIntStateOf(0) }

      Column(
         modifier = modifier.fillMaxWidth(),
         horizontalAlignment = Alignment.CenterHorizontally
      ) {
         FocusSwitch(
            isFocused = isFocusModeEnabled,
            onToggleChange = { isFocusModeEnabled = it }
         )

         if (isFocusModeEnabled) {
            SessionTracker(
                count = sessionsCompleted,
                onSessionComplete = { sessionsCompleted++ }
            )
         }
      }
   }
   ```
   * `mutableStateOf` - indicates data that triggers UI updates
   * `remember` - tells compose to keep the value across recompositions
* **stateless composable** - gets state from parent, reusable across screens
 
   ```
   @Composable
   fun FocusSwitch(isFocused: Boolean, onToggleChange: (Boolean) -> Unit) {
      Row(verticalAlignment = Alignment.CenterVertically) {
         Text("Deep Work Mode: ${if (isFocused) "ACTIVE" else "OFF"}")
         Switch(
            checked = isFocused,
            onCheckedChange = onToggleChange
         )
      }
   } 
   ```