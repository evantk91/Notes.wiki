* UI tests are **instrumented tests** that run on a real device or emulator
* Add test tags to the UI

   ```
   OutlinedTextField(
      value = password,
      onValueChange = { password = it },
      modifier = Modifier.testTag("password_field")
   )

   Button(
      onClick = { login() },
      enabled = isValid,
      modifier = Modifier.testTag("login_button")
   ) {
      Text("Login")
   }
   ```
   * test tags add information to the semantics tree, which is a hidden layer that describes the UI for tools
* Set up the test class

   ```
   @HiltAndroidTest
   class LoginScreenTest {

      @get:Rule(order = 0)
      val hiltRule = HiltAndroidRule(this)

      @get:Rule(order = 1)
      val composeTestRule = createAndroidComposeRule<MainActivity>()

      // Tests...
   }
   ```
   * `@HiltAndroidTest` - tells Hilt to create a special test version of the dependency graph
   * `HiltAndroidRule` - JUnit rule that initializes Hilt before each test