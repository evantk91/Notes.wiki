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
* **test runners** allow you to build collections of tests (test suites) by providing methods suited for expressing tests and by outputting informative information when a test fails
## Debugging
* error messages will sometimes point at a specific line and the error description will indicate the error
* sometimes the error is triggered by a false value produced and used in an invalid way
* putting strategic console.log calls into the program is a good way of gathering information
* you can also use the debugger capabilities of your browser to set up **breakpoints**, where you can inspect the values of bindings at that point 