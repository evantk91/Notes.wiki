## Introduction
* if a program is a crystallized thought, you can roughly categorize bugs into those 
   * caused by the thoughts being confused
   * caused by mistakes introduced while converting a thought to code
## Language
* JavaScript's looseness is a hinderance
* JavaScript rarely causes an error from nonsensical computation - instead producing NaN or undefined
* mistake will manifest itself later, after the bogus value has traveled through several functions
## Strict Mode
* JavaScript can be made stricter by enabling strict mode in the file or function body

   ```
   function canYouSpotTheProblem() {
      "use strict";
      for(counter = 0; counter < 10; counter++) {
         console.log("Happy happy");
      }
   }
   canYouSpotTheProblem();
   ```
   * in strict mode, an error is reported for excluding the let keyword
   * this does not work when the binding already exists as a global binding
* In strict mode, this binding holds the value undefined in functions that are not called as methods
   * outside of strict mode, this refers to the global object
   * if you accidentally call a method in strict mode, JavaScript will produce an error as soon as it tries to read something from this

      ```
      "use strict";
      function Person(name) { this.name = name; }
      let ferdinand = Person("Ferdinand");
      ```
* "use strict" rarely hurts and might help you solve your problem
## Types
* JavaScript only considers types when actually running the program and even tries to implicitly convert values to the type it expects
* A lot of mistakes come from being confused about the kind of value that goes into or out of a function
* There are several JavaScript dialects that add types to the language and check them such as **TypeScript**
## Testing
* automated testing is the process of writing a program that tests another program
* writing tests is a bit more work than testing manually
   * it only takes a few seconds to verify your program still behaves properly in all situations you wrote tests for
   * when you break something, you will immediately notice
* **test runners** allow you to build collections of tests (**test suites**) by providing methods suited for expressing tests and by outputting informative information when a test fails
## Debugging
* error messages will sometimes point at a specific line and the error description will indicate the error
* sometimes the error is triggered by a false value produced and used in an invalid way
* putting strategic console.log calls into the program is a good way of gathering information
* you can also use the debugger capabilities of your browser to set up **breakpoints**, where you can inspect the values of bindings at that point
## Error Propagation
* If your program communicates with the outside world, it is possible to get malformed input, to become overloaded with work or to have the network fail
* We can report the bad input to the user

   ```
   function promptNumber(question) {
      let result = Number(prompt(question));
      if (Number.isNaN(result)) return null;
      else return result;
   }
   ``` 
* this can have downsides when the function can return every possible kind of value
* it can also lead to awkward code
## Exceptions
* a mechanism that makes it possible for code that runs into a problem to raise an **exception**
* an exception can be any value
* **unwinding the stack** - an exception jumps out of not just the current function but also any of its callers all the way down to the first call that started the execution
* you can **catch** an exception along the stack and do something to address the problem

   ```
   function promptDirection(question) {
      let result = prompt(question);
      if (result.toLowerCase() == "left") return "L";
      if (result.toLowerCase() == "right") return "R";
      throw new Error("Invalid direction: " + result);
   }

   function look() {
      if (promptDirection("Which way?") == "L") {
         return "a house";
      } else {
         return "two angry bears";
      }
   }

   try {
      console.log("You see", look());
   } catch (error) {
      console.log("Something went wrong: " + error);
   }
   ```
* **throw** keyword is used to raise an exception
* catching is done by wrapping a piece of code in a **try** block, followed by the **catch** keyword
* When the **try** block causes an exception, the **catch** block is evaluated
* the **Error** constructor is a standard JS constructor that creates an object with a message property
   * instances of this can also gather information about the call stack that existed when the exception was created (**stack trace**)
* big advantage: error handling code is necessary only at the point where the error occurs and at the point where it is handled
## Cleaning Up After Exceptions
* an exception can be used to prevent side effects from taking place
* even functions that don't look like they will throw an exception might do so in exceptional circumstances
* one way to address this is to use _fewer_ side effects
* you can also compute new values instead of changing existing data
* **finally** block is used to run code after the try block no matter what happens

   ```
   function transfer(from, account) {
      if(account[from] < amount) return;
      let progress = 0;
      try {
         accounts[from] -= amount;
         progress = 1;
         accounts[getAccount()] += amount;
         progress = 2;
      } finally {
         if(progress == 1) {
            accounts[from] += amount;
         }
      }
   }
   ```
* the program above tracks the progress and repairs the damage if the program aborted at the inconsistent state
* the finally block does not interfere with the exception
## Selective Catching
* an **unhandled** exception is a reasonable way to signal a broken program and the JavaScript console will provide some information about which function calls were on the stack when the problem occurred
* for problems that are _expected_ to happen during routine use, crashing with an unhandled exception is a terrible strategy
* When a **catch** body is entered, all we know is something in our **try** body caused an exception
* JavaScript **does not support selectively catching** exceptions and either catches all or none
* When we want to catch a specific kind of exception, we can do this by checking in the **catch** block whether the exception we got is the one we are interested in and rethrowing it otherwise

   ```
   class InputError extends Error {}

   function promptDirection(question) {
      let result = prompt(question);
      if (result.toLowerCase() == "left") return "L";
      if (result.toLowerCase() == "right") return "R";
      throw new InputError("Invalid direction: " + result);
   }

   for(;;) {
      try {
         let dir = promptDirection("Where?");
         console.log("You chose ", dir);
         break;
      } catch(e) {
         if(e instanceof InputError) {
            console.log("Not a valid direction. Try again.");
         } else {
            throw e;
         }
      }
   }
   ```
* InputError objects behave like Error objects, except that they have a different class by which we can recognize them
* this will catch only instances of InputError and let unrelated exceptions through
## Assertions
* checks inside a program that verify that something is the way it is supposed to be
* not used to handle situations that can come up in normal operation but to find programmer mistakes
* you want to reserve assertions for mistakes that are easy to make

   ```
   function firstElement(array) {
      if(array.length == 0) {
         throw new Error("firstElement called with []");
      }
      return array[0];
   }
   ```
