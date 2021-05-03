## Introduction
* what parts of your programs can interact with specific variables or methods from other parts of your program
* As Java programs become bigger with multiple objects and classes, access and scope become important
## Public and Private
* **public** and **private** keywords define what parts of the code has access to other parts of the code
* using **public** upon declaration allows any other class to access it
* we almost always make classes or constructors public

   ```
   public class Dog {
      public String name;
      public int age;

      public Dog(String input_name, int input_age) {
         name = input_name;
         age = input_age;
      }

      public void speak() {
         System.out.println("Arf Arf! My name is " + name + " and I am a good dog!");
      }
   }
   ```
* when a instance variable or method is marked as private, you can only access those structures from elsewhere inside that same class
## Encapsulation
* The private keyword allows **encapsulation**
   * by making methods and instance variables private, we can encapsulate our code into bundles of logic
   * by limiting access, we are able to segment our code into individual units 
## Accessor and Mutator Methods
* When we write classes, we often make all of our instance variables **private**
* to give other classes access to a private instance, we can write an **accessor method**

   ```
   public class Dog {
      private String name;

      public String getName() {
         return name;
      }
   }
   ```
* **Mutator methods** allow other classes to reset the value stored in private instance variables

   ```
   public class Dog {
      private String name;

      public void setName(String newName) {
         name = newName;
      }

      public static void main(String[] args) {
         Dog myDog = new Dog("Cujo");
         myDog.setName("Lassie");
      }
   }
   ```
* Helper methods are often designated as **private** to encapsulate calculations that are not directly called
## Scope
* determined by where the variable is declared
* a variable declared inside a method is only available within that method's scope
* similarly, parameters passed into a method is also only available within that method's scope
* this also extends to conditionals and loops
## this keyword
* local variables are often created that have the same name as instance variables
* instance variables are designated using the **this** keyword

   ```
   public class Dog {
      public String name;

      public Dog(String inputName) {
         name = inputName; 
      }

      public void speakNewName(String name) {
         System.out.println("Hello, my new name is" + this.name);
      }

      public static void main(String[] args) {
         Dog a = new Dog("Fido");
         Dog b = new Dog("Odie");

         a.speakNewName("Winston"); //prints "Fido"
         b.speakNewName("Darla");  //prints "Odie"
      }
   }
   ```
* we often have instance variables with the same name as parameters in constructors

   ```
   public Dog(String name) {
      this.name = name;
   }
   ``` 
* Note: using this for instance variables is not explicitly necessary. If there is no local variable with the dame name, Java will know to use the instance variable with that name.
* this keyword can be used to serve as a placeholder for calling an object in a method. This refers to the object that calls the method.

   ```
   public void resetSettings() {
      this.setBrightness(0);
      this.setVolume(0);
   }
   ```
