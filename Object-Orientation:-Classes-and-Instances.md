## Introduction
* each class has the ability to generate copies of itself
* each class instance contains unique data, often set upon creation
## Class syntax
* Introduced in ES2015
* class keyword is syntactic sugar over the JS prototypal object structure (All objects inherit properties and methods from a prototype)
## Constructor method
* constructor method allows us to pass arguments and assign them to instance variables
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