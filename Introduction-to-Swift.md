* About Swift
   * compiled language - requires compiler to translate into machine code
   * statically typed
      * variables must have a specific data type when declared
      * variables cannot change their data type once defined
      * function arguments and return types have explicit type requirements
   * protocol oriented
      * offers more flexibility
      * emphasis on defining protocols
      * protocols do not provide implementations
      * offers safer, more modular and maintainable applications
* Data types
   * Strings
      * escape sequences - allow for embedding expressions and variables
      * unicode escapes - allow for embedded emojis and special characters
* Variables
   * mutable value
   * var keyword
   * type can be inferred from value
* Constants
   * immutable value
   * let keyword
* Tuple
   * compound type
   * you can access using index, tupleName.index
   * can be created from variables
* Array
   * array type can be inferred by the values
   * subranges can be used to get a range of items
   * subranges retain the indices of the original array
* Strings
   * collections of characters
   * matching strings
      * hasPrefix and hasSuffix
   * String Indices
      * String.index type
      * to get other indices, we use index(_:offsetBy:)

         ```
         var i = str.index(str.startIndex, offsetBy: 4)
         ```

   * getting a substring

      ```
      var str = "Hello, world!"
      var start = str.index(str.startIndex, offsetBy: 7)
      var end = str.index(str.startIndex, offsetBy: 11)
      var substring = str[start...end]

      var newString = String(substring)
      ```

    * Note: substring retains the reference of the original string
* Dictionary
    * collection of key-value pairs
    * each key is unique
    * all keys must have the same type and all values must have the same type
    * dictionary types can be inferred implicitly
    
       ```
       var prices: [String: Double] = [
          "bread": 2.99,
          "oatmeal": 1.25,
          "bananas": 4.44
       ]
       ```
    * optional types are denoted with ? - type is optional when inferred
    * forced unwrap operator (!) - only use when you are certain the value of lookup exists
    * adding/updating key - assign value to a key or new key
    * removing key - assign nil to the key
        * removeValue method will remove key and assign value to a variable
* Sets
   * Unordered, Unique, all values have the same type
* Control Flow and Conditionals
   * arrays, dictionaries and sets are all iterable
   * use **for-in**

      ```
      var primes = [2,3,5,7,11]
      for prime in primes {
         print(prime)
      }
      ```
   * iterating over a dictionary
   
      ```
      var prices = [
         "bread": 2.99,
         "oatmeal": 1.25,
         "bananas": 4.44
      ]

      for (item, price) in prices {
         print("Price of \(item) is $\(price).")
      }
      ```
   * ****break**** - stops iteration immediately and continues execution after iteration block
   * ****continue**** - stops execution of the current code block and begins execution with the next value
   * while
      * looping based on a condition
      * variable scope - variables declared inside a loop are only available inside the loop

          ```
          var i = 0
          while i > 0 {
             print(i)
             i = i - 1
          }
          print("Blastoff!")
          ```
       * **repeat-while** - loop must be executed at least once 
   * conditional branching
       * if, else if, else
          
          ```
          var number = Int.random(in: -10...10)

          if number > 0 {
             print("The number is positive.")
          } else if number == 0 {
             print("The number is 0.")
          } else {
             print("The number is negative.")
          }
          ``` 
       * ternary operator
          ```
          var n = Int.random(in: -10...10)
          n > 0 ? print("Positive!") : print("Not positive!")
          ```
    * optional unwrapping with **if let**
       
       ```
       var prices = [
          "bread": 2.99,
          "oatmeal": 1.25,
          "bananas": 4.44 
       ]

       if let bananaPrice = prices["bananas"] {
	  print("Bananas cost \(bananaPrice)") // executes safely!
       }

       if let milkPrice = prices["milk"] {
	  print("Milk costs \(milkPrice)") // never executed!
       }
       ```
    