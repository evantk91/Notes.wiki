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
3. Navigate between screens
 
   