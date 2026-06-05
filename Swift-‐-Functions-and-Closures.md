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

      ```
      func greet(withGreeting greeting: String, to person: String) {
         print("\(greeting), \(person)!")
      }

      greet(withGreeting: "Hey", to: "Alice")
      ```

   * to call a function without a label, use an underscore

      ```
      func greet(_ person: String) {
         print("Hello, \(person)!")
      }

      greet("Jane")
      ```
* Default values - passing the parameter becomes optional

   ```
   func greet(person: String, nicely: Bool = true) {
      if nicely {
         print("Hello, \(person)!")
      } else {
         print("Oh, it's \(person) again...")
      }
   }

   greet(person: "Bob")
   ```
* **inout** - allows parameters to be passed in by reference
   * this allows the parameter to be modified

      ```
      function doubleNumber(number: inout Int) {
         number *= 2
      }

      doubleNumber(number: &myValue)
      ```
* **recursive functions** - function that calls itself with an end condition

   ```
   func factorial(_ n: Int) -> Int {
      return n <= 1 ? 1 : n * factorial(n-1)
   }
   ```
* functions as data
   * functions can be passed as arguments and have a type

      ```
      func executeTwice(function: (String) -> Void, value: String) {
         function(value)
         function(value)
      }

      func greet(person: String) {
         print("Hello, \(person)!")
      }

      let myPrintFunction = greet
      executeTwice(function: myPrintFunction, value: "Jane")
      ```
   * we can return functions as well
   
      ```
      func outerFunction() -> () -> String {
         func innerFunction() -> String {
            return "I am a nested function."
         }

         return innerFunction
      }

      var functionAsData = outerFunction()
      ```
* Closures
   * block of code that has captured a reference from the surrounding context
   * the following example captures the context of count in the incremeter inner function

      ```
      func createIncrementer() -> () -> Int {
        var count = 0
        func incrementer() -> Int {
          count += 1
          return count
        }
        return incrementer
      }

      var increment = createIncrementer()
      ```
    * Anonymous functions - declaring a function without a name
      * very useful when using functions as arguments
      
        ```
        let ascendingNumbers = numbers.sorted(by: { (a: Int, b: Int) -> Bool in
           return a < b
        })
        ```
      * simplifications
         * eliminate type information
         * use shorthand argument names
         * remove keyword

            ```
            let sortedNumbers = numbers.sorted(by: { (a: Int, b: Int) -> Bool in
               return a < b
            })

            let sortedNumbers = numbers.sorted(by: { a, b in return a < b })

            let sortedNumbers = numbers.sorted(by: { return $0 < $1 })

            let sortedNumbers = numbers.sorted(by: { $0 < $1 })
            ```
* Abstractions
   * common built in higher-order function
      * **map** - returns result of applying transformation to each element
         
         ```
         let numbers = [1, 2, 3, 4, 5]
         let squaredNumbers = numbers.map { $0 * $0 }
         ```
      * **filter** - returns array containing all elements satisfying predicate
         * **predicate** is a function that determines whether a condition is true or false
         
            ```
            let numbers = [1, 2, 3, 4, 5]
            let evenNumbers = numbers.filter { $0 % 2 == 0 }
            ```

      * **reduce** - combines all elements based on function

         ```
         let numbers = [1, 2, 3, 4, 5]
         let sum = numbers.reduce(0) { $0 + $1 }
         ```
   * custom abstractions
      * T is the generic type
      
         ```
         func applyOperation<T>(_ array: [T], operation: (T) -> T) -> [T] {
            return array.map(operation)
         }
         ```
   
