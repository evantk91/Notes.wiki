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