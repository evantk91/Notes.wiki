## Introduction
* syntactic sugar - "we made the thing easier to type and to read, but underneath it is doing something a lot more complicated"
* the ES2015 object-oriented model simplifies the "prototypal object oriented" model that JS actually works in
## Prototypal Inheritance Model
* Programming is an exercise in applied philosophy
* In Plato's theory of forms, he suggests we can form a foggy idea of what a thing is
* Aristotle argues that everything is based off a pre-existing pattern or _prototype_
* Ultimately, both class-based and prototype-based models are ways of describing how to create instances from a common ancestor
## Constructor Functions
* we would like a mechanism to construct objects with the same attributes
* we can write a _factory_ function as follows:

   ```
   function User(name, age, hometown) {
      return {
         name,
         age,
         hometown
      }
   }

   let byronPoodle = User("Karbit's Byron By the Bay", 5, "Manhattan")
   ```

* the issue with this is it is not clear that the object is a user
* we tell JavaScript to specify the object as a specific type using the keyword **new**
* In order to use new, we need to write a **constructor** function
   * this tells function to set properties on _itself_
   * **new** keyword tells function to create a copy of itself and set the properties on the new copy leaving the original _unchanged_
   * the _new copy_ is passed into the constructor function

   ```
   function User(name, email) {
      this.name = name;
      this.email = email;
   }

   let lauren = new User("Lauren", "lauren@example.com");
   ```
* One problem with this design is it is incredibly memory inefficient
## Using Prototypes
* when instances of a class share a method, we can place the method in a place called the "prototype"
* we can access the **prototype** of a constructor function by adding the attribute to the class name

   ```
   function User(name, email) {
      this.name = name;
      this.email = email;
   }

   User.prototype.sayHello = function() {
      console.log(`Hello everybody, my name is ${this.name}`);
   }
   ```
* the prototype is an object
* sharing methods between instances of a class improves efficiency   