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
   * `@Before` - tells JUnit to run this function before each test
   * **test isolation** - by creating a new view model before each test, we test in isolation

   ```
   @Test
   fun addPoints_withCombo_doublesPoints() {
      viewModel.switchCombo()
      viewModel.addPoints(10)

      assertEquals(20, viewModel.score.value)
   }
   ```
   * `@Test` - tells JUnit this function is a test
   * **arrange-act-assert**
      * arrange - set up the conditions for the test
      * act - perform the action you want to test
      * assert - check that the result is what you expect  