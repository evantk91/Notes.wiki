## Introduction
* functions can be passed around like "primitive data types"
* Javascript loves to do interesting things with functions
## Function Declaration
* we use a _pointer_ to call or invoke a function

   ```
   function razzle() {
      console.log("You've been razzled!");
   }
   ```
* razzle is the pointer in the above case
* a function can be **hoisted** - called before they are defined
* a function must be defined using a function declaration for hoisting to work

   ```
   razzle();
   function razzle() {
      console.log("You've been razzled!");
   }
   ```
## Function Expressions
* function expressions can return primitive values
* function expressions can also return a function itself

   ```
   (function() {
      console.log("Yet more razzling");
   })
   ```
* the grouping operator is used to distinguish the above as a function expression rather than a function declaration
* it tells JS to interpret as a value whats inside the parentheses
## Anonymous Functions
* function that does not have a name
* anonymous functions cannot be called using a pointer
* anonymous functions are commonly used as **callbacks**

   ```
   const button = document.getElementById('button');
   button.addEventListener('click', function() {
      console.log('Yet more razzling');
   });
   ```
## Function as an Expression
* we can declare a variable and assign the function to the variable

   ```
   const fn = function() {
      console.log("Yet more dazzling!!";
   }
   ```
* function expressions are _not hoisted_ similar to any variable assignment
## Instantly Invoked Function Expression (IIFE)
* an anonymous function is defined and invoked immediately

   ```
   (function(baseNumber){ return baseNumber + 3 })(2);
   ```
* the first parentheses are interpreted as the function expression and the second parentheses invoke the function
## Scope Chain
* JavaScript has "function-level" scope
* a function defined within another function has access to variables in the outer function(s)
* however, functions do not have access to variables defined in functions nested inside them

   ```
   function outer(greeting, msg="It's a fine day to learn") {
      const innerFunction = function(name, lang="Python") {
         return `${greeting}, ${name}! ${msg} ${lang}`;
      }
      return innerFunction("student", "JavaScript");
   }

   outer("Hello"); \\ => "Hello, student! It's a fine day to learn JavaScript"
   ```
* Note: the values being passed to the inner function have to be changed in the body of the outer function
* Lets have the outer function return the inner function

   ```
   function outer(greeting, msg="It's a fine day to learn") {
      const innerFunction = function(name, lang="Python") {
         return `${greeting}, ${name}! ${msg} ${lang}`;
      }
      return innerFunction;
   }

   outer("Hello")("student", "JavaScript");
   ```
* We can tighten this up further by just returning the function expression

   ```
   function outer(greeting, msg="It's a fine day to learn") {
      return const innerFunction = function(name, lang="Python") {
         return `${greeting}, ${name}! ${msg} ${lang}`;
      }
   }

   outer("Hello")("student", "JavaScript");
   ```
## Closure
* we refer to the inner function as a **closure** - it encloses the function-level scope of its parent
* it carries information it sees outside of the parent's scope

   ```
   const [answer, theBase] = (
      function (thingToAdd) {
         const base = 3;
         return [
            function() { return base + thingToAdd; },
            function() { return base; }
         ];
      }
   )(2)
   ```
* answer and theBase are **closures**, they have access to the base variable. When executed, they "let out" the values of the sum and the base number.
