* unit test run on the JVM
* keep business logic separated from the Android framework
* test setup:

   ```
   class ScoreViewModelTest {

      private lateinit var viewModel: ScoreViewModel

      @Before
      fun setup() {
         viewModel = ScoreViewModel()
      }

      // Tests go here...
   }
   ``` 