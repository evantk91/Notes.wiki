## Introduction
* use **if** and **switch** to make conditionals
* use **for-in**, **while**, and **repeat-while** to make loops
* parentheses around the condition are optional. Braces around the body are required.
* the conditional _must be a Boolean expression_
* **optionals** - using **if** and **let** together can check for values that may be missing

   ```
   var optionalName: String? = "Mark"
   if let name = optionalName {
      greeting = "Hello, \(name)"
   }
   ```