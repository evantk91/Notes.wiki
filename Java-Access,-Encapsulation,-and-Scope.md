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
* The private keyword allows **encapsulation**
   * by making methods and instance variables private, we can encapsulate our code into bundles of logic
   * by limiting access, we are able to segment our code into individual units 