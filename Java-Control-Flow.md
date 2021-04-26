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
## If-Then-Else
* conditional statement ensures that exactly one of two code blocks will be run
* if _condition_ is true, then do something. Else, do something different.

   ```
   if(isFilled) {
      System.out.println("Shipping")
   } else {
      System.out.println("Order not ready")
   }
   ```
