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
## Call Stacks and Recursion
* stack of **frames** that are used for functions that we are calling (Last In First Out)
* **frame** is created in memory and pushed onto a call stack
* Example:

   ```
   function add(num1, num2) {
      output = num1 + num2;
      return output;
   }
   ```
   * a frame is created for add function
   * the frame is then pushed onto the call stack
   * the parameters then get the arguments passed in
   * expression on the right side is evaluated then the result is stored in a new variable
   * the return statement of the function is then executed and the function is discarded from the call stack
* when a new function is called, a new frame is created and placed at the top of the call stack
* For recursive function calls, a new frame is created for each function calls until the base case is called
