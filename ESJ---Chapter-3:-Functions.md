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
* when multiple bindings have the same name, the innermost binding is seen
* scopes can be nested for functions and blocks created inside another function
## Functions as Values
* a function binding can be reassigned, passed as an argument to a function, used in an arbitrary expression
## Declaration Notation
* function keyword can be used to declare the function

   ```
   function square(x) {
      return x * x;
   }
   ```
* function declarations are moved to the top of their scope
   * this is known as **hoisting**
   * allows the freedom to order code in a way that seems meaningful
## Arrow Notation
* functionally similar to function expressions
* added as a way to write small function expressions in a less verbose way

   ```
   const square1 = (x) => {return x * x;}
   const square2 = x => x * x;
   const horn = () => {
      console.log("Toot");
   }
   ```
## Call Stack
* computer must remember the context in which a function call happens
* every time a function is called, the current context is stored on top of the **call stack**
* when the function returns, it removes the top context from the stack and uses it as the context
## Optional Arguments
* JavaScript is extremely broad-minded about the number of arguments you pass to a function
* if you pass too many, the extra ones get ignored. If you pass too few, the missing are assigned undefined.
* this can be used to allow a function to be called with a different number of arguments

   ```
   function minus(a, b) {
      if(b === undefined) return -a;
      else return a - b;
   }
* you can give a parameter a default value used if the value is not given when the function is called
## Closure
* local bindings are created anew for every call
* **closure** - ability to reference a specific instance of a local binding in an enclosing scope
* a function that references bindings from local scopes around it is called a closure
* When called, a function body sees the environment _in which it is created_, not the environment in which it is called
## Recursion
* a function that calls itself
* recursive solutions are **slower** than iterative solutions
* speed vs. elegance
* recursion can be the best way to solve certain problems that require exploring and processing branches

   ```
   function findSolution(target) {
      function find(current, history) {
         if(current === history) {
            return history;
         } else if(current > target) {
            return null;
         } else {
            return find(current + 5, `(${history} + 5)`) ||
                   find(current + 3, `(${history} + 3)`) ||
         }
      }
      return find(1, "1");
   }
   ```
## Growing Functions
* two natural ways to write functions:
   * taking repeated functionality out and putting it into a function
   * you need a functionality that you haven't written yet that deserves its own function
* try to use a _single concept_ when naming a function
* useful principle is to not add cleverness unless you need it
## Functions and Side Effects
* functions that create values are easier to combine in new ways than functions that directly perform side effects
* **pure function** - value producing function that has no side effects and does not rely on the side effects of other code
* pure functions can be replaced by its return value without changing the meaning of the code
* side effects can be useful for certain purposes