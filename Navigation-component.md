* **Navigation component** - simple framework for routing, backstack management, argument passing
* Components:
   * **Navigation graph** - static map that defines all possible routes 
   * **NavHostFragment** - region where destinations are rendered
   * **NavController** - reads the map and drives transitions between locations
* Navigation graph is an XML resource with **destinations** and **actions**
   * destinations - individual screens
   * actions - paths between screens, arguments passed, back stack behavior, transition animation
* **Safe args** is a Gradle plugin that generates type-safe navigation classes
* Integrates with standard navigation widgets using **NavigationUI** utility class