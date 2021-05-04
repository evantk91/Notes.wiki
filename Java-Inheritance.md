## Introduction
* a Java class can inherit traits from another class
* inheritance saves us the headache of redefining the same class traits over and over
* _Parent_ class - class that another class inherits from
* _Child_ class - class that inherits from another class
## Inheritance in Practice
* We extend a subclass from a superclass using the **extends** keyword

   ```
   class Triangle extends Shape {
      ...
   }
   ```
* subclass has access to all variables and methods of the superclass
* most Java programs utilize multiple classes
   * each class requires its own file
   * only one file runs the main() method