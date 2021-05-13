* A function can be declared using a **function declaration**
* This creates a _named_ function that can be invoked

   ```
   function foo() {
      return 'bar';
   }
   ```
* A function can also be written as a **function expression**
* An _anonymous_ function is assigned to a variable name
* the expression is evaluated to a function that can be invoked

   ```
   const foo = function() {
      return 'bar'
   } 
   ```
* The differences between function declaration and using a function expression are minute. The use of one or the other is a preference.
* The arrow function allows us to cut down on typing

   ```
   let add = (parameter1, parameter2) => parameter1 + parameter2
   ```