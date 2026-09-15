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
         * field uses `lateinit var` since the field is set after the object is created
         * For view models, use `@HiltViewModel` instead
   * injecting into view models
      * most real apps use view models as the main place for logic

         ```
         @HiltViewModel
         class MainViewModel @Inject constructor(
            private val themePreferences: ThemePreferences
         ) : ViewModel() {

            fun checkTheme(): Boolean {
               return themePreferences.isDarkMode()
            }
         }
         ```
         * view models use **constructor injection**

   * providing external classes with modules
      * if we need to inject a class that we cannot change, we create a **Hilt module**
      
         ```
         @Module
         @InstallIn(SingletonComponent::class)
         object NetworkModule {

            @Provides
            @Singleton
            fun provideRetrofit(): Retrofit {
               return Retrofit.Builder()
                  .baseUrl("https://api.example.com/")
                  .build()
            }
         }
         ```
         * `@Module` - tells Hilt that this object provides dependencies
         * `@InstallIn(SingletonComponent::class)` - dependencies should be part of Hilt container
         * `@Provides` - marks function that creates a dependency
-------------------------------
**Advanced Hilt patterns:**
* Bind an interface to its implementation
   * We often use interfaces to hide the details of a class
   * Hilt needs to know about the **connection** between the interface and the implementation
   * Hilt module:

      ```
      @Module
      @InstallIn(SingletonComponent::class)
      abstract class DataModule {

         @Binds
         @Singleton
         abstract fun bindDataRepository(
            dataRepositoryImpl: DataRepositoryImpl
         ): DataRepository
      }
      ```
      * module gives Hilt extra information about how to build dependencies
      * `@InstallIn` tells Hilt the scope of the module
      * `@Binds`
         * connects the interface to its implementation
         * when asked for a `DataRepository`, give the `DataRepositoryImpl` instead
* create qualifier annotations
   * when two implementations share the same interface
   * Hilt does not know which to provide
 
      ```
      interface ApiService {
         fun fetchData(): String
      }

      class InternalApiService : ApiService {
         override fun fetchData() = "Internal data"
      }

      class PublicApiService : ApiService {
         override fun fetchData() = "Public data"
      }
      ```
   
   * We create special tags called **qualifiers**

      ```
      @Qualifier
      @Retention(AnnotationRetention.BINARY)
      annotation class InternalApi

      @Qualifier
      @Retention(AnnotationRetention.BINARY)
      annotation class PublicApi
      ```
      * `@Qualifier` - meta-annotation, this is a special tag that helps distinguish between similar dependencies
      * `@Retention(AnnotationRetention.BINARY)` - controls when the annotation is kept
      * `annotation class` - class used only as a label

* provide dependencies using @Provides
   * API classes come from external library

      ```
      @Module
      @InstallIn(SingletonComponent::class)
      object NetworkModule {

         @InternalApi
         @Provides
         @Singleton
         fun provideInternalApi(): ApiService = InternalApiService()

         @PublicApi
         @Provides
         @Singleton
         fun providePublicApi(): ApiService = PublicApiService()
      }
      ```
      * use object here since methods are not abstract
      * `@Provides` 
         * tells Hilt what to inject using creation code
         * we can set up complex objects with many parameters
      * qualifier marks the functions so Hilt can tell them apart
      * `@Singleton` - create object only once and reuse it everywhere          
* Inject with correct qualifier
   * here we update to annotate the api service with the qualifier

      ```
      @Singleton
      class DataRepositoryImpl @Inject constructor(
         @PublicApi private val apiService: ApiService
      ) : DataRepository {

         override fun getMessage() = "Repository says: ${apiService.fetchData()}"
      }
      ```


      

