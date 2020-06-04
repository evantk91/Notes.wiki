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