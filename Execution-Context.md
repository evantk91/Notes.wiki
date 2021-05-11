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
## Access Implicitly Set Context in an Object 
* when a function is called, it gets an execution context passed in
* the context will be whatever the function is 'called on'
   
   ```
   let speak = function() { return `It ain't easy being ${this.name}` }
   let frog = { name: "Kermit" }
   let pig = { name: "Miss Piggy" }
   frog.speak = speak
   pig.speak = speak
   frog.speak()
   pig.speak()
   ```
## Accessing Implicitly Set Global Object in a Function Expression
* when a function is invoked and its not defined inside an object, JavaScript invisibly adds the global object
* in the browser environment, the global object is the **window**

   ```
   let contextReturner = function() {
      return this
   }

   contextReturner() === window //=> true
   ```
