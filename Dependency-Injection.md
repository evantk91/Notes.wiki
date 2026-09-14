* class creating its own dependencies leads to **tight coupling**
* **Dependency injection**
   * a class declares what it needs
   * a centralized DI layer constructs and delivers them at the right moment
* Constructor injection
   * requirements arrive through the constructor
   * object is fully formed at creation
-----------------------------------------------------
* **Hilt** is a dependency injection framework
* Hilt setup:
   * bootstrap the Hilt application
      * Hilt needs a starting point to set itself up
      * create a custom Application class for this purpose

         ```
         @HiltAndroidApp
         class HiltApplication : Application()
         ```
      * `@HiltAndroidApp`
         * Hilt generates code at compile time that sets up the dependency injection system
         * creates a container that holds all our dependencies
      * this class adds custom setup code to the basic `Application` class
   * register the class in the manifest

      ```
      <application
         android:name=".HiltApplication"
         android:label="@string/app_name"
         ... >
         ...
      </application>
      ```
      * this tells android to use `HiltApplication` as the main application class
   * define an injectable class
      * create a class that we want Hilt to manage

         ```
         @Singleton
         class ThemePreferences @Inject constructor() {
            fun isDarkMode(): Boolean {
               // Preference fetching logic
               return true
            }
         }
         ```
         * `@Inject` - tells Hilt how to create the class when asked for it
         * `@Singleton` - tells Hilt only create one instance
         * Other scopes
            * `@ActivityScoped` - one instance per activity
            * `@ViewModelScoped` - one instance per view model
            * `@FragmentScoped` - one instance per fragment
         * if a scope is not specified, Hilt creates a new instance every time one is requested
         * pick scope based on the life of the object 
   * inject dependencies into Android classes
      * when Hilt cannot use construction inject, we use a special annotation
      
         ```
         @AndroidEntryPoint
            class MainActivity : ComponentActivity() {

            @Inject
            lateinit var themePreferences: ThemePreferences

            override fun onCreate(savedInstanceState: Bundle?) {
               super.onCreate(savedInstanceState)
               // themePreferences is now ready to use
            }
         }
         ```
            * `@AndroidEntryPoint` - tells Hilt to inject dependencies into this Android class
            * Hilt fills any `@Inject` fields before the Activity starts running
            * For view models, use `@HiltViewModel` instead


      

