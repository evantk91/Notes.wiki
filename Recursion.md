## Introduction
* solving a larger problem by solving smaller instances of the same problem
* often involving calling a function within itself
* involves an **exit condition** or a **base case**

   ```
   function recursive(input) {
      if (input <= 0) {
         return input;
      } else {
         output = recursive(input - 1);
         return output;
      }
   }
   ```

* base case is required to stop the recursive call of the function
* limitations:
   * there may be limits on call stack
   * there may be situations where recursion may be less readable or more time intensive
## Factorial Function
* the factorial function can be written recursively

   ```
   def factorial(n) {
      if(n === 0) {
         return 1;
      }
      return n * factorial(n - 1);
   }      
   ```
## Reverse String Function
   ```
   function reverseStr(input) {
      if(input.length === 0) {
         return "";
      } else {
         let firstChar = input[0];
         let subStr = input.slice(1);
         
         return reverseStr(subStr) + firstChar;
      } 
   }
   ```
