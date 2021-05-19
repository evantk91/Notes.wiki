## Introduction
* the more complicated our code gets, the harder it is to understand and change it
* it becomes increasingly difficult to follow the flow of actions in your code as more and more functions are introduced
* Object Orientation can be used to design our code to be easier to read, understand and change
## Definition
* Consider the following code:

   ```
   let name = 'Evan';
   let age = 34;

   function sayHello(nameOfPerson) {
      console.log(`Hello, my name is ${nameOfPerson}.`);
   }

   function sayAge(age) {
      console.log(`I am ${age} years old.`);
   }

   function haveBirthday(age) {
      return age + 1;
   }
   ```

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
* Instead of receiving arguments, methods have access to the **properties** as this.name and this.age
* We have encapsulated all the information and behaviors that represent a person
## Benefits of Object Orientation
* Easier to Change
   * easier to extend code
   * encourages good organization in the future
* Offers Better Data Control
   * by encapsulating data in a class, we can protect that data from unexpected changes
   * methods have a specific purpose and only interacts with the data they are supposed to
   * data encapsulated is carried along with its instance to be used wherever
* Easy to Replicate
   * once we establish the data and methods of a class, we can create as many copies as we need
   * each instance carries with it unique data and the methods that use the data
* Improves Understanding by Adding Meaning
   * all classes are structured in a consistent way
   * we can represent systems of interrelated things