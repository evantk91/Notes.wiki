## Introduction
* object-oriented programming is a set of techniques that use objects as the central principle of program organization
* object-oriented programming has shaped the design of many programming languages
## Encapsulation
* divide program into smaller pieces that are responsible for managing its own state
   * knowledge can be kept local
   * the rest of the program does not need to be aware of whats going on in the piece
   * whenever there are local changes, only the code directly around it needs to be updated
* different pieces of the program interact through **interfaces**
* program pieces are modeled using **objects**
* interfaces consist a specific set of **public** methods and properties
* **private** members:
   * JavaScript does not yet have a way to prevent accessing private methods and properties
   * private members are denoted by an underscore by convention
   * typically, the available interface is described in documentation or comments
## Methods
* usually methods do something with the object it is called on
* the binding **this** points to the object that it is called on

   ```
   function speak(line) {
      console.log(`The ${this.type} rabbit says '${line}'`);
   }

   let whiteRabbit = {type: "white", speak};
   let hungryRabbit = {type: "white", speak};

   whiteRabbit.speak("Oh my ears and whiskers, how late it's getting!")
   ```
* If we want to pass this explicitly, you can use a function's **call** method which is passed the value for this and the parameters for the function call

   ```
   speak.call(hungryRabbit, "Burp!");
   \\ => The hungry rabbit says 'Burp!'
   ```
* arrow functions _do not bind_ their own this, but can see the this binding of the scope around them

   ```
   function normalize() {
      console.log(this.coords.map(n => n / this.length));
   }

   normalize.call({coords: [0, 2, 3], length: 5});
   // => [0, 0.4, 0.6]
   ```
* the function above references this from inside a local function
## Prototypes
* **prototype** is another object that is used a fallback source of properties
* when an object gets a request for a property that it does not have, its prototype will be searched for the property
* **Object.getPrototypeOf** returns the prototype of an object

   ```
   Object.getPrototypeOf(Math.max) //=> Function.prototype
   ```
* prototype objects have a prototype themselves to indirectly provide methods
* **Object.create** can be used to create an object with a specific prototype

   ```
   let protoRabbit = {
      speak(line) {
         console.log(`The ${this.type} rabbit says '${line}'`);
      }
   }

   let killerRabbit = Object.create(protoRabbit);
   killerRabbit.type = "killer";
   killerRabbit.speak("SKREEE!");
   // => The killer rabbit says 'SKREEE!'
   ```
* a property like speak(line) in an object expression is a shorthand way of defining a method
* an individual object contains the properties that apply only to itself and derives shared properties from its prototype
## Classes
* defines the shape of a type of object
* an object is an **instance** of a class
* To create an instance, you have to make an object that derives from the proper prototype, but also make sure it has the properties that instances of the class are supposed to have

   ```
   function makeRabbit(type) {
      let rabbit = Object.create(protoRabbit);
      rabbit.type = type;
      return rabbit;
   }
   ```
* putting **new** keyword in front of a function call treats the function as a **constructor**
   * this means an object with the right prototype is automatically created, bound to this in the function, and returned
   * constructors automatically get a property named **prototype** which holds an empty object derived from Object.prototype
   * you can add properties to the prototype object

   ```
   function Rabbit(type) {
      this.type = type;
   }

   Rabbit.prototype.speak = function(line) {
      console.log(`The ${this.type} rabbit says '${line}' `)
   }

   let weirdRabbit = new Rabbit("weird");
   ```
* Note: the actual prototype of a constructor is Function.prototype. The prototype property of the constructor holds the prototype used by _instances_ created through it.