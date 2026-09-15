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
   * `createAndroidComposeRule<MainActivity>()`
      * launches the MainActivity before each test
      * gives us access to the Compose UI inside the activity
      * closes the activity cleanly after the test
   * `createComposeRule()` can be used for testing composables in isolation
* Perform user actions

   ```
   @Test
   fun loginSuccess_navigatesToDashboard() {
      composeTestRule.onNodeWithTag("username_field").performTextInput("admin")
      composeTestRule.onNodeWithTag("password_field").performTextInput("password123")

      // Ensure the button state reacted properly
      composeTestRule.onNodeWithTag("login_button").assertIsEnabled()

      // Physically submit the form
      composeTestRule.onNodeWithTag("login_button").performClick()
   }
   ```

   * `onNodeWithTag` is used for searchin the UI for a composable with the given test tag
   * other ways include `onNodeWithText`, `onNodeWithContentDescription`, `onAllNodesWithTag`
   * `performTextInput` simulates the user typing into a text field
* wait for async operations
  
   ```
   composeTestRule.waitUntil(5000) {
      composeTestRule.onAllNodesWithTag("welcome_message").fetchSemanticsNodes().isNotEmpty()
   }
   ```
   * `waitUntil` waits for the condition to become true
   