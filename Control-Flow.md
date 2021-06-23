## Introduction
* use **if** and **switch** to make conditionals
* use **for-in**, **while**, and **repeat-while** to make loops
* parentheses around the condition are optional. Braces around the body are required.
* the conditional _must be a Boolean expression_
* **optionals** - using **if** and **let** together can check for values that may be missing. A question mark after the type of a value marks the value as optional.

   ```
   var optionalName: String? = "Mark"
   if let name = optionalName {
      greeting = "Hello, \(name)"
   }
   ```
* a default value can be provided to an optional value

   ```
   let nickname: String? = nil
   let fullName: String = "John Appleseed"
   let informalGreeting = "Hi \(nickname ?? fullName)"
   ```