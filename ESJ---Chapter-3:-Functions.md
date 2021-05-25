## Introduction
* functions define new vocabulary
* vocabulary available tends to be precisely defined. Thus, we have to introduce new concepts.
## Defining a Function
* regular binding whose value is the function

   ```
   const square = function(x) {
      return x * x;
   }
   ```
* return statement determines the value the function returns
* return keyword without an expression or no return statement returns **undefined**
* parameters are set by the caller of the function
## Bindings and Scopes
* bindings defined outside of any function or block have **global** scope
* bindings created for function parameters or declared inside a function have **local** scope
* bindings declared with **let** or **const** are local to the block they are declared in
* the var keyword creates a binding that is visible globally

   ```
   let x = 0;
   if(true) {
      let y = 20;
      var z = 30;
   }

   console.log(x + z); => 40
   ```

