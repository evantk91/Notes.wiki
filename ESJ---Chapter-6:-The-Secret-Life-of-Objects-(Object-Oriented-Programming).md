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
   * many objects don't directly have Object.prototype as their prototype but instead have another object (Function.prototype, Array.prototype) that provides a different set of default properties
   * prototype objects will also themselves have prototypes (Object.prototype) that indirectly provide methods

      ```
      Object.getPrototypeOf(Math.max) //=> Function.prototype
      ```
* **Object.create** can be used to create an object with a specific prototype
   * speak(line) in an object expression is a shorthand way of defining a method
   * an individual object contains the properties that apply only to itself 
(type) and derives shared properties from its prototype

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

## Classes
* defines the shape of a type of object - what methods and properties it has
   * an object is an **instance** of a class
   * prototypes are useful for defining properties for which all instances of a class share the same value
   * properties that differ per instance need to be stored directly in the objects themselves 
* To create an instance, you have to make an object that derives from the proper prototype, but also make sure it has the properties that instances of the class are supposed to have

      ```
      function makeRabbit(type) {
         let rabbit = Object.create(protoRabbit);
         rabbit.type = type;
         return rabbit;
      }
      ```
* if you put the **new** keyword in front of a function call, the function is treated as a **constructor**
   * this means an object with the right prototype is automatically created, bound to **this** in the function, and returned
   * constructors automatically get a property named **prototype** which holds an empty object derived from **Object.prototype**
   * prototype object is found by taking the prototype property of the constructor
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

* Note: the actual prototype of a constructor is Function.prototype since constructors are functions. The prototype _property_ of the constructor holds the prototype object used by _instances_ created through it.
## Class Notation
* JavaScript classes are constructor functions with a prototype property
* In 2015, the **class** keyword was introduced
   * allows us to define a constructor and a set of methods all in a single place.
   * the **constructor** method provides the blueprint for the object instances and is _bound_ to the class name
   * any number of methods may be written inside the declaration's braces and are packaged into the constructor's _prototype_ object

      ```
      class Rabbit {
         constructor(type) {
            this.type = type;
         }

         speak(line) {
            console.log(`The ${this.type} rabbit says '${line}'`);
         }
      }

      let killerRabbit = new Rabbit("killer");
      let blackRabbit = new Rabbit("black");
      ```

* class declarations currently _only allow_ methods to be added to the prototype 
* non-function values can be added to the prototype after declaring the class
* class can be used in both statements and expressions
   * When used as an expression, it produces the constructor as a value
   * You are allowed to omit the class name in a class expression.

      ```
      let object = new class { getWord() {return "hello";} };
      console.log(object.getWord()); // => hello
      ```

## Overriding Derived Properties
* When you add a property to an object, the property is added to the object _itself_
* if there was already a property with the same name in the prototype, this property will _no longer_ affect the object

   ```
   Rabbit.prototype.teeth = "small";
   console.log(killerRabbit.teeth); //=> small
   killerRabbit.teeth = "long, sharp, and bloody";
   console.log(killerRabbit.teeth); //=> long, sharp, and bloody
   console.log(blackRabbit.teeth); //=> small
   console.log(Rabbit.prototype.teeth); //=> small
   ```
* overriding properties can be used to express exceptional properties in instances of a more generic class of objects
* non-exceptional objects take a standard value from the prototype
* overriding is also used to give the function and array prototypes a different method from the basic object prototype
## Maps
* map is a data structure that associates values with other values
* Using plain objects as maps is dangerous
   * plain objects derive from Object.prototype
   * it is possible to create objects with no prototype
* JavaScript has a class, Map, which stores a mapping and allows any type of key

   ```
   let ages = new Map();
   ages.set("Boris", 39);
   ages.set("Liang", 22);
   ages.set("Julia", 62);
   ```
* If plain object is used as a map
   * **Object.keys** returns only the objects own keys, not those in the prototype
   * **hasOwnProperty** ignores the object's prototype and can be used instead of in

      ```
      console.log({x: 1}.hasOwnProperty("x")) //=> true
      console.log({x: 1}.hasOwnProperty("toString")) //=> false
      ```
## Polymorphism
* When a piece of code is written to work with objects that have a certain interface, any kind of object that happens to support this interface can be plugged into the code
* this allows values of different shapes to work with the same interface
## Symbols
* **symbols** are values created using the Symbol() function and are _unique_
* property names can also be symbols

   ```
   let sym = Symbol("name");
   Rabbit.prototype[sym] = 55;
   console.log(blackRabbit[sym]);

* multiple symbols can have the same string passed to it
* suitable for defining interfaces

   ```
   const toStringSymbol = Symbol("toString");
   Array.prototype[toStringSymbol] = function() {
      return `${this.length} cm of blue yarn`;
   }

   console.log([1, 2][toStringSymbol]());
   ```

* it is possible to include symbol properties in object expressions and classes by using square brackets around the property name

   ```
   let stringObject = {
      [toStringSymbol]() { return "a jute rope"; }
   };

   console.log(stringObject[toStringSymbol]());
   ```
## The Iterator Interface
* When an object is passed to a for/of loop it is expected to be **iterable**
   * it has a method named with the **Symbol.iterator** symbol 
   * when called, returns an object providing a second interface, iterator
   * **iterator.next()** returns an object representing the next result
   * the returned object has a value property and a done property which is true when there are no more results

      ```
      let okIterator = "OK"[Symbol.iterator]();
      console.log(okIterator.next());
      //=> {value: "O", done: false}
      console.log(okIterator.next());
      //=> {value: "K", done: false}
      console.log(okIterator.next());
      //=> {value: undefined, done: true}
      ```
* Lets implement an iterable data structure
   * this class stores its content in a single array of elements
   * constructor takes a width, a height and an optional function that will be used to fill in the values
   * get and set methods are used to retrieve and update elements

      ```
      class Matrix {
         constructor(width, height, element = (x, y) => undefined) {
            this.width = width;
            this.height = height;
            this.content = [];

            for (let y = 0; y < height; y++) {
               for (let x = 0; x < width; x++) {
                  this.content[y * width + x] = element(x, y);
               }
            }
         }

         get(x, y) {
            return this.content[y * this.width + x];
         }
  
         set(x, y, value) {
            this.content[y * this.width + x] = value;
         }
      }
      ```
* the iterator can be written as the following class
   * tracks the progress of iterating over a matrix in its x and y properties
   * next() checks if bottom of matrix is reached => creates the object holding the value => updates the position, moving to the next row if necessary

      ```
      class MatrixIterator {
         constructor(matrix) {
            this.x = 0;
            this.y = 0;
            this.matrix = matrix;
         }

         next() {
            if(this.y == this.matrix.height) return {done: true};

            let value = {x: this.x,
                         y: this.y,
                         value: this.matrix.get(this.x, this.y)};
            this.x++;
            if(this.x == this.matrix.width) {
               this.x = 0;
               this.y++;
            }
            return {value, done: false};
         }
      }
      ```
* We can set up the matrix to be iterable

   ```
   Matrix.prototype[Symbol.iterator] = function() {
      return new MatrixIterator(this);
   };
   ```
* We can now loop over the matrix

   ```
   let matrix = new Matrix(2, 2, (x, y) => `value ${x}, ${y}`);
   for(let {x, y, value} of matrix) {
      console.log(x, y, value);
   }
   ```
## Getters, Setters and Statics
* method used to read an object property are called **getters**
* method used to write an object property are called **setters**
* the class below stores temperatures as Celsius, but allows you to get or set temperatures in Fahrenheit

   ```
   class Temperature {
      constructor(celsius) {
         this.celsius = celsius;
      }

      get fahrenheit() {
         return this.celsius * 1.8 + 32;
      }

      set fahrenheit(value) {
         this.celsius = (value - 32) / 1.8;
      }

      static fromFahrenheit(value) {
         return new Temperature((value - 32) / 1.8);
      }
   }
   ```
* **static** methods are attached to the constructor rather than the prototype object and won't have access to class instances
## Inheritance
* prototype for a new class derives from the old prototype, but adds new definitions

   ```
   class SymmetricMatrix extends Matrix {
      constructor(size, element = (x, y) => undefined) {
         super(size, size, (x, y) => {
            if (x > y) return element(y, x);
            else return element(x, y);   
         });
      }

      set(x, y, value) {
         super.set(x, y, value);
         if(x != y) {
            super.set(y, x, value);
         }
      }
   }
   ```
* **superclass** is the class that is derived from, **subclass** is the derived class
* the superclass constructor is called through the **super** keyword
   * we can pass arguments to the superclass constructor using super()
   * super can be used as an object to call the superclass methods, for example, super.set()    
* Inheritance fundamentally ties classes together and should not be the first tool used for program organization
* **instanceof** operator will tell if an object is derived from a specific class
   
   ```
   console.log(new SymmetricMatrix(2) instanceof Matrix); \\=> true
   ```
## Summary of Object Oriented Programming Principles
* **Encapsulation** - objects can specify an interface and tell other objects to interact only through the interface. The remainder of the details of the object are hidden.
* **Polymorphism** - code written to use an interface automatically knows how to work with any number of different objects that provide the interface
* **Inheritance** - a class can be extended from another existing class to introduce new properties and methods