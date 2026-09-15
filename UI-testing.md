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
   * test tags add information to the semantics tree