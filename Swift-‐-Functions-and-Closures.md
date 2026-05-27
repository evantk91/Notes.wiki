* reusable block of code that performs a specific task
* functions allow for
   * reusability
   * maintenance
   * testing
* functions are of the form:

   ```
   func functionName(parameters) -> ReturnType {
      // function body
   }
   ```
* argument labels
   * if no argument label is given, the default is the parameter name
   * to call a function without a label, use an underscore
 
      ```
      func greet(withGreeting greeting: String, to person: String) {
         print("\(greeting), \(person)!")
      }

      greet(withGreeting: "Hey", to: "Alice")
      ```