* **Single Activity Architecture**
   * app only has one activity
   * all screens are built with Composables
---------------------------------------------
### **Jetpack Compose Navigation** library:
1. Define Type-Safe Route Contracts:
   * We define each screen as a class or object

      ```
      @Serializable
         sealed class Screen {
            @Serializable object TeamsList : Screen()
            @Serializable data class TeamDetail(val teamId: Int) : Screen()
            @Serializable object Standings : Screen()
         }
      ```
      * `@Serializable` - convert objects into a format that can be saved or passed around
      * Compose navigation turns the route objects into URLs behind the scenes
      * `sealed class` - only the classes I list here can be a screen
      * `object` is used when screen does not need any data, `data class` is used when data is passed
2. Set Up the Central NavHost
   * NavHost is the main container managing all the screens
      ```
      @Composable
      fun MainApp() {
         val navController = rememberNavController()

         Scaffold(
            bottomBar = { BottomNavigationBar(navController, bottomNavItems) }
         ) { innerPadding ->
            NavHost(
               navController = navController,
               startDestination = Screen.TeamsList,
               modifier = Modifier.padding(innerPadding)
            ) {
               composable<Screen.TeamsList> { TeamsScreen(navController) }

               composable<Screen.TeamDetail> { backStackEntry ->
                  val detail: Screen.TeamDetail = backStackEntry.toRoute()
                  TeamDetailScreen(navController, detail.teamId)
               }

               composable<Screen.Standings> { StandingsScreen() }
            }
         }
      }
      ```
      * `NavController` is the object that controls navigation
         * knows which screen is shown
         * keeps track of the history
         * performs movement between screens
      * `NavHost` is passed the controller, the start destination and any modifiers
      * TeamDetail needs data
         * `backStackEntry` gives us information about the current navigation event
         * `backStackEntry.toRoute()` convets this information into the Screen.TeamDetail object
      
3. Navigate between screens

   ```
   @Composable
   fun TeamsScreen(navController: NavHostController) {
      LazyColumn {
         items(MockData.teams) { team ->
            TeamItem(team) {
               navController.navigate(Screen.TeamDetail(team.id))
            }
         }
      }
   }
   ```
   * `TeamScreen` receives `navController`
   * when a user taps a `TeamItem`
      * creates a new `Screen.TeamDetail` object with the selected team's ID
      * tells navController to go to that screen
   * `navController.popBackStack()` - removes current screen from the back stack and returns to the previous one

4. Bottom Navigation Bar

   ```
   NavigationBarItem(
      selected = isSelected,
      onClick = {
         navController.navigate(item.route) {
            popUpTo(navController.graph.findStartDestination().id) { saveState = true }
            launchSingleTop = true
            restoreState = true
         }
      },
      icon = { Icon(item.icon, contentDescription = null) },
      label = { Text(item.label) }
   )
   ```
   * `popUpTo(navController.graph.findStartDestination().id) { saveState = true }`
      * remove all screens from the backstack until we reach the start destination
      * saves the state of those removed screens
   * `launchSingleTop = true` - prevents opening of the same screen multiple times
   * `restoreState = true` - restores the state of the screen we are going to
 
   