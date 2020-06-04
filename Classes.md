## Introduction to Classes
* used to produce similar objects
* serves as a template for creating objects

  ```
  class Dog {
    constructor(name) {
      this._name = name;
      this._behavior = 0;
    }

    get name() {
      return this._name;
    }
    get behavior() {
      return this._behavior;
    }   

    incrementBehavior() {
      this._behavior ++;
    }
  }
  ```

## Constructor
* method that creates a new instance of the class

  ```
  class Dog {
    constructor(name) {
      this.name = name;
      this.behavior = 0;
    }
  }
  ```

* _this_ refers to an instance of the class
* an instance is an object that contains the property names and methods of the class with unique property values

  ```
  const hailey = new Dog('Hailey');
  ```
## Methods
* getter syntax is similar to objects
* methods are not separated by commas
* properties prepended by underscores indicates properties that should not be accessed directly

   ```
   class Dog {
      constructor(name) {
         this._name = name;
         this._behavior = 0;
      }

      get name() {
         return this._name;
      }

      get behavior() {
         return this._behavior;
      }

      incrementBehavior() {
         this._behavior++;
      }
   }
   ```

## Inheritance
* when multiple classes share properties or methods, they can **inherit** from a parent class
   ```
   class Animal {
      constructor(name) {
         this._name = name;
         this._behavior = 0;
      }

      get name() {
         return this._name;
      }

      get behavior() {
         return this._behavior;
      }   

      incrementBehavior() {
         this._behavior++;
      }
   } 
   ```
* We can extend the shared properties and methods to the subclass, Cat:
   ```
   class Cat extends Animal {
      constructor(name, usesLitter) {
         super(name);
         this._usesLitter = usesLitter;
      }
   }
   ```
* **extends** makes the methods of the animal class available inside of the cat class
* **super** calls the constructor of the parent class
* **super** must always be called before using the **this** keyword

* the benefits of inheritance grow as the number and size of your subclasses increase
* you can change the properties of multiple subclasses using a parent class
## Static Methods
* methods called directly from the class, but not from an instance of the class
* denoted using the **static** keyword

  ```
  class Animal {
    constructor(name) {
      this._name = name;
      this._behavior = 0;
    }

    static generateName() {
      const names = ['Angel', 'Spike', 'Buffy', 'Willow', 'Tara'];
      const randomNumber = Math.floor(Math.random()*5);
      return names[randomNumber];
    }
  } 
  ```