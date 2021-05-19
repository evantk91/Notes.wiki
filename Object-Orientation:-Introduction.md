## Introduction
* the more complicated our code gets, the harder it is to understand and change it
* it becomes increasingly difficult to follow the flow of actions in your code as more and more functions are introduced
* Object Orientation can be used to design our code to be easier to read, understand and change
## Definition
* we can write code that structurally establishes relationships between data and functions
   * our code becomes a collection of cells
   * each cell has separated information like behaviors, variables

   ```
   class Person {
      constructor(name, age) {
         this.name = name;
         this.age = age;
      }

      sayHello() {
         console.log(`Hello, my name is ${this.name}.`);
      }

      sayAge() {
         console.log(`I am ${this.age} years old`);
      }

      haveBirthday(age) {
         console.log(`It's my birthday`);
         this.age += 1;
      }
   }
   ```
* We can initialize an instance of the class as follows:

   ```
   let evan = new Person('Evan', 34);
   ```