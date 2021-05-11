## Introduction
* Execution context can be used to refactor our code
* Key definitions:
   * **execution context** - when functions run, they have an associated object that goes along with them which they can access by the keyword this
   * **this** - reference to the object that represents the function's execution context
   * **call**
      * a method on a function that calls the function
      * provide a new execution context as the first argument
      * the arguments you want to send to the function after the first argument
   * **apply**
      * a method on a function that calls the function
      * provide a new execution context as the first argument
      * the arguments you want to send to the function as an array
   * **bind**
      * returns a copy of the function but with the execution context "set" to the argument thats passed to bind
## Execution Context
* When a function is called, it is provided an execution context
* execution context is an object either implicitly or explicitly passed
* we can explicitly pass a context using the methods call, apply and bind
## this keyword
* returns the current execution context while the function is being run