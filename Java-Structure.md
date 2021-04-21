## Introduction
* Java is popular for server side programming
* Released by Sun Microsystems in 1995
* Java virtual machine ensures same code can be run on different operating systems and platforms
## Java Structure
* Java programs have at least one class and one main method
   * each class represent one real-world idea
      * the name of the class _must_ match the name of the program
      * capitalize each word (pascal case)
   * curly braces indicate the scope of a class or method
      * classes or methods are camel-cased
   * main method runs the tasks making up the program

      ```
      public class Review {
         public static void main(String[] args) {
         ...
         }
      }
      ```
* Java comments add helpful context to humans

   ```
   public class Review {
      public static void main(String[] args) {
         //single line comment

         /* 
         multi-line comment to say more stuff
         */

         /**
         Javadoc comment that will be eventually used in documentation
         make sure comments like these are especially thoughtful
         */

         ...
      }
   }
   ```
* Java statements
   * Java uses methods that come from objects
   * objects are packages of state and behavior, often modeled on the real-world

      ```
      System.out.println("Hello World!")
      ```
   * out is an object responsible for various types of output
   * out is located within another object called System, representing our computer in our program
   * **semicolons** mark the end of a statement
* white space is not interpreted by Java but is used to make code more readible

* Java is a compiled language
   * compiler catches mistakes
   * compilers transform code into an executable class 
## Java vs. Javascript:
* **statically** typed vs. **dynamically** typed
   * In Java, you have to declare the type of variable and it must remain that type
   * In Javascript, variable declarations are dynamic and can change type
* **class** based vs. **prototype** based object oriented language
   * you are not bound to a code pattern (classes) in JavaScript
   * In Java, we are required to wrap code in class declarations

      ```
      public class CheeseCurls {
         public static void main(String[] args) {
            System.out.println("Here's a bag of Cheese curls");
         }
      }
      ```

   * javascript has class based structure but are not bound to it
* Java can be less prone to bugs in the long run and their is less upkeep effort
   * slow start, stable future (Java) vs. easier to build faster (JavaScript)
* Java dominates android app applications, large scale stable applications