## Introduction
* represents decision making in our program
* conditional statements allow us to be selective in which portions will run
* conditional statements check a boolean condition and run a block of code depending on the condition
## If-Then Statement
* most simple control flow statement
* tests an expression of truth then executes a block of code

   ```
   if(isValid) {
      ...
   }
   ```
* if conditional is brief, we can omit the curly braces entirely

   ```
   if(true) System.out.println("Brevity is the soul of wit"); 
   ```
## If-Then-Else Statement
* conditional statement ensures that exactly one of two code blocks will be run
* if _condition_ is true, then do something. Else, do something different.

   ```
   if(isFilled) {
      System.out.println("Shipping")
   } else {
      System.out.println("Order not ready")
   }
   ```
## Chained Conditional Statement
* conditional statement can be chained together to check as many conditions as required
* the first condition to evaluate to true will have the code block run

   ```
   if(condition1) {
      ...
   } else if(condition2) {
      ...
   } else if(condition3) {
      ...
   } else {
      ...
   }
   ```
## Switch Statement
* alternative to chaining if-then-else conditions together
* check a given value against any number of conditions and run the code block where there is a match
* when no value matches, the **default** block is run

   ```
   switch(...) {
      case case1:
         ...
         break;
      case case2:
         ...
         break;
      case case3:
         ...
         break;
      default:
         ...
   }
   ``` 
* **break** keyword is used to end the statement after a match is found
## Conditional Operators
* conditional operators combine two conditionals evaluating to a single boolean value
   * Conditional-And: &&
   * Conditional-Or: ||
   * Logical-Not: !
* conditional operators can be combined
* order of operations is as follows:
   1. conditions placed in parentheses
   2. NOT !
   3. AND &&
   4. OR ||
