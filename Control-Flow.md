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
* **switch** statement
   * after executing the code inside the switch case matched, the program exits from the switch statement
   * default case is required to make the switch statement exhaustive

      ```
      let vegetable = "red pepper"
      switch vegetable {
         case "celery":
            print("Add some raisins and make ants in a log.")
         case "cucumber", "watercress":
            print("That would make a good tea sandwich")
         case let x where x.hasSuffix("pepper"):
            print("Is it a spicy \(x)?")
         default:
            print("everything is good in soup")
      }
      ```
* **for-in** loop can be used to iterate over a dictionary

   ```
   let interestingNumbers = [
      "Prime": [2, 3, 5, 7, 11, 13],
      "Fibonacci": [1, 1, 2, 3, 5, 8],
      "Square": [1, 4, 9, 16, 25]
   ]

   var largest = 0
   var largestType: String = "Prime"
   for (type, numbers) in interestingNumbers {
      for number in numbers {
         if number > largest {
            largest = number
            largestType = type
         }
      }
   }
   ```
* Use **while** loops to repeat until a condition changes. Putting the condition at the end allows the loop **runs at least once**.

   ```
   var m = 2
   repeat {
      m *= 2
   } while m < 100
   ```

* we can keep an index in a loop by using **..<** to make a range of indices. **..<** omits the upper value, while using **...** includes the upper value.
  
   ```
   var total = 0
   for i in 0..<4 {
      total += i
   }
   ```
