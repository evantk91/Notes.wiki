* use func keyword to declare a function
* use -> to separate the parameter names and types from the function's return type

   ```
   func greet(_ person: String, on day: String) -> String {
      return "Hello \(person), today is \(day)."   
   }
   greet("John", on: "Wednesday")
   ```

* use a **tuple** to return a compound value. Elements can be referred to by either name or by number

   ```
   func calculateStatistics(scores: [Int]) -> (min: Int, max: Int, sum: Int) {
      var min = scores[0]
      var max = scores[0]
      var sum = 0
      for score in scores {
         if score > max {
            max = score
         } else {
            min = score
         }
         sum += score 
      }
      return (min, max, sum)
   }

   let statistics = calculateStatistics(scores: [5, 3, 100, 3, 9])
   print(statistics.sum)
   print(statistics.2)
   ```
* functions can be nested and nested functions have access to the outer function's scope.

   ```
   func returnFifteen() -> Int {
      var y = 10
      func add() {
         y += 5
      }
      add()
      return y
   }
   ```
* functions are a **first-class type**
   * functions can return another function
      
      ```
      func makeIncrementer() -> ((Int) -> Int) {
         func addOne(number: Int) -> Int {
            return 1 + number
         }
         return addOne
      }
      ```
   * functions can take a function as an argument

      ```
      func hasAnyMatches(list: [Int], condition:) {
         for item in list {
            if condition(item) {
               return true
            }
         }
         return false
      }

      func lessThanTen(number: Int) -> Bool {
         return number < 10
      }

      var numbers = [20, 19, 7, 12]
      hasAnyMatches(list: numbers, condition: lessThanTen)
      ```
* functions are a special case of **closures**
   * closures have access to variables and functions that were available where the closure was created, even if the closure is executed in a different scope
   * we can write a closure without a name as follows

      ```
      numbers.map({ (number: Int) -> Int in
         let result = 3 * number
         return result
      })
      ```
   * when a closure's type is already known, you can omit the type of its parameters, its return type, or both

      ```
      let mappedNumbers = numbers.map({ number in 3 * number })
      ```
   * you can refer to parameters by number
   * when a closure is the only argument to a function, you can omit the parentheses entirely

      ```
      let sortedNumbers = numbers.sorted { $0 > $1 }
      ```            