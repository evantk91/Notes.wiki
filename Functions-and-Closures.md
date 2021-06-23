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