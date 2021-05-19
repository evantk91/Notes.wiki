## Introduction
* each class has the ability to generate copies of itself
* each class instance contains unique data, often set upon creation
## Class syntax
* Introduced in ES2015
* class keyword is syntactic sugar over the JS prototypal object structure (All objects inherit properties and methods from a prototype)
## Constructor method
* constructor method allows us to pass arguments and assign them to instance properties
* constructor is where any initial data is defined

   ```
   class Fish {
      constructor(name, age) {
         this.name = name;
         this.age = age;
      }
   }

   let redFish = new Fish('Red', 3);
   ```
* the keyword **this** is a reference to the instance we are creating
* **this** is used to access the properties and methods
## Private Properties
* Currently, there is no official way to make a property private
* One common convention to indicate that a property is no intended to be accessed outside of the class is an underscore
   
   ```
   class Transaction {
      constructor(amount, date, memo) {
         this._amount = amount;
         this._date = date;
         this._memo = memo;
      }
   }
   ```
* it is still possible to modify these properties. It is just suggested that the properties should only be accessed through class methods.