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
* when a function is invoked and its not defined inside an object, JavaScript invisibly adds the **global object**
* in the browser environment, the global object is the **window**

   ```
   let contextReturner = function() {
      return this
   }

   contextReturner() === window //=> true
   ```
## Prevent Implicitly Setting a Global Object in Function Calls
* "use strict" inside of a function will stop passing the implicit execution context of the global object
* If "use strict" is placed at the top of a JavaScript file, it will apply this rule to all functions

   ```
   function noInferringAllowed() {
      "use strict"
      return this
   }

   noInferringAllowed() === undefined //=> true
   ```
## Access Implicitly Set New Object in Object-Oriented Programming Constructor
* this is implicitly set when new instances of classes are created

   ```
   class Poodle {
      constructor(name, pronoun) {
         this.name = name;
         this.pronoun = pronoun;
         this.sonicAttack = "ear-rupturing atomic bark"
         this.mostHatedThing = "noises in the apartment hallway"
      }
   }
   ```
## Explicit Override Context
* call and apply allow us to override the execution context
* instead of passing in a record as a parameter, it can be assumed as a context and thus accessible via **this**
* call and apply take in a **thisArg** as the first argument. The argument becomes the **this** inside of the function.

   ```
   let asgardianBrothers = [
      {
         firstName: "Thor",
         familyName: "Odinsson"
      },
      {
         firstName: "Loki",
         familyName: "Laufeysson-Odinsson"
      }
   ]

   function introWithContext(line) {
      return `${this.firstName} ${this.familyName} says: ${line}`
   }

   let phrase = "I like this brown drink very much, bring me another!"
   introWithContext.call(asgardianBrothers[0], phrase);
   ```
* suppose we can to create a function that is permanently bound to an object
* bind method returns a function that is "hard set" to what is pass into bind
* bind makes a copy of the functionality but will all this references locked in place

   ```
   let asgardianBrothers = [
      {
         firstName: "Thor",
         familyName: "Odinsson"
      },
      {
         firstName: "Loki",
         familyName: "Laufeysson-Odinsson"
      }
   ]

   function introWithContext(line) {
      return `${this.firstName} ${this.familyName} says: ${line}`
   }

   let thorIntro = introWithContext.bind(asgardianBrothers[0]) 
   thorIntro("Hi, Jane");
   thorIntro("I love snakes");
   ```
## The Lost Context Bug
* bug is caused by the fact that function expressions and declarations inside of other functions do not automatically use the same context as the other function

   ```
   let configuration = {
      frontContent: "Happy Birthday, Odin One-Eye!",
      insideContent: "From Asgard to Nifelheim, you're the best all-father ever. \n\nLove",
      closing: {
         "Thor": "Admiration, respect, and love",
         "Loki": "Your son"
      },
      signatories: [
         "Thor",
         "Loki"
      ]
   }

   let printCard = function() {
      console.log(this.frontContent)
      console.log(this.insideContent)
   
      this.signatories.forEach(function(signatory) {
         let message = `${this.closing[signatory]}, ${signatory}`
         console.log(message)
      })
   }
   ```
* Inside the forEach, the execution context is not the configuration object. It is the global object
* A function defaults to the global scope as its execution context and it does not get its parents execution context automatically
* Several solutions to this issue:
   * we could pass an argument for thisArg after the function expression. This explicitly provides a context for the function.
 
      ```
      let printCard = function() {
         console.log(this.frontContent)
         console.log(this.insideContent)
   
         this.signatories.forEach(function(signatory) {
            let message = `${this.closing[signatory]}, ${signatory}`
            console.log(message)
         }, this)
      }

      printCard.call(configuration)
      ```
   * we could also accomplish this similarly using **bind**

      ```
      let printCard = function() {
         console.log(this.frontContent)
         console.log(this.insideContent)

         let contextBoundForEachExpr = function(signatory) {
            let message = `${this.closing[signatory]}, ${signatory}`
            console.log(message)
         }.bind(this)
   
         this.signatories.forEach(contextBoundForEachExpr)
      }

      printCard.call(configuration)      
      ```
    * We could assign the context to a variable and leverage function level scope to regain access to the outer context
    * by using an assignment, we put the original context within the function level scope that the inner function encloses as a closure

      ```
      let printCard = function() {
         console.log(this.frontContent)
         console.log(this.insideContent)

         let outerContext = this

         this.signatories.forEach(function(signatory) {
            let message = `${outerContext.closing[signatory]}, ${signatory}`
            console.log(message)
         })
      }

      printCard.call(configuration)
      ```
    * In ES6, the arrow function expression allows us to automatically bound a function to its parent's context without creating a context of its own
    * arrow functions are more predictable since they do not create their own context
    * arrow functions are used commonly as anonymous functions passed as first-class data into another function

      ```
      let printCard = function() {
         console.log(this.frontContent)
         console.log(this.insideContent)

         let outerContext = this

         this.signatories.forEach(s => console.log(`${this.closing[s]}, ${s}`))
      }

      printCard.call(configuration)
      ```
