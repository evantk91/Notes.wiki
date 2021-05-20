## Introduction
* What if we have classes that exhibit many of the same behaviors?
* In JavaScript, we can create child object classes that inherit methods and properties from their "parent" classes
* This allows code bases to be maintainable by sharing and reusing code in a beneficial manner
## Use extends Keyword
* The extends keyword is used in class declarations to create a class which is a child of another class

   ```
   class Pet {
      constructor(name, sound) {
         this.name = name;
         this.sound = sound;
      }

      speak() {
         return `${this.name} says ${this.sound}!`
      }
   }

   class Dog extends Pet {
      ...
   }
   ```
* In addition to inheriting functionality, each child class extends the functionality of the parent
## Use of the super method
* In a child class contstructor, **super** method is used to call the parent constructor before continuing with the child constructor
* if we need to define custom behavior in a child constructor we can do so without having to override or ignore the parent

   ```
   class Dog extends Pet {
      constructor(name, breed) {
         super(name);
         this.breed = breed;
      } 
   }
   ```
* the super keyword can also be used as an object when referring to a parent class' properties or methods

   ```
   get info() {
      if(super.owner) {
         return `${this.name} is a ${this.breed} owned by ${super.owner}`;
      }
      return `${this.name} is a ${this.breed}`;
   }
   ```
* using super as an object is useful in situations where a parent class contains a static method that we want to expand on in a child class
## Liskovs Substitution Principle
* **Liskov's substitution principle** - objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program
* an instance of a parent class should be replaceable with an instance of a child class
* child classes can expand upon what they inherit without modifying what they inherit
* To uphold Liskov's substitution principle, either choose to not inherit from the same parent or we can create a ancestor class
* chains of inheritance where children change the data and behaviors they inherit, we can potentially introduce bugs
* In general, the fewer levels of inheritance, the better. Too much inheritance can make our code inflexible.