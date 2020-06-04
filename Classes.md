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