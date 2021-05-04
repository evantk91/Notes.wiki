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
## Inheriting the Constructor
* the **super()** method acts like the parent constructor inside the child class constructor

   ```
   class Triangle extends Shape {
      Triangle() {
         super(3);
      }
   }
   ```
* we can also write the constructor to call the parent constructor (the parent class' no-argument constructor is called)
* the shape constructor is called first. Then, we set this.numSides to 3.

   ```
   class Triangle extends Shape {
      Triangle() {
         this.numSides = 3;
      }
   }
   ```
## Parent Class Aspect Modifiers
* child class does not inherit its parent's private members
* we can use the modifier **protected** to allow child classes to access the member and to files in the package its contained in

   ```
   class Shape {
      protected double perimeter;
   }
   ```
* the **final** keyword disallows any child classes from changing that method
## Polymorphism
* Polymorphism - a child class shares information and behavior of its parent while also incorporating its own functionality
* Through inheritance, you can use a child in the same context as its parent

   ```
   String makeJuice(Fruit fruit) {
      return "Apple juice and " + fruit.squeeze();
   }

   Orange orange = new Orange();
   System.out.println(juicer.makeJuice(orange));
   ```
* Advantages of Polymorphism:
   * simplifying syntax
   * reducing cognitive overload for developers
* particularly helpful when we want to develop our own Java packages
* Note: we cannot use a generic parent class instance where a child instance is required
## Method Overiding
* We can use polymorphism to override parent class methods
* We do this when we want the child method to have the same name but behave a bit differently

   ```
   class BankAccount {
      protected double balance;

      public BankAccount(double balanceIn) {
         balance = balanceIn;
      }

      public void printBalance() {
         System.out.println("Your account balance is $" + balance);
      }
   }

   class CheckingAccount extends BankAccount {
      public CheckingAccount(double balance) {
         super(balance);
      }

      @Override
      public void printBalance() {
         System.out.println("Your checking account is $" + balance);
      }
   }
   ```

* Note: in order to properly override, child method has the same method name, return type, and parameters
* we can use super to call a superclass's method instead of the overriden subclass method

   ```
   class CheckingAccount extends BankAccount {
      public CheckingAccount(double balance) {
         super(balance);
      }

      @Override
      public void printBalance() {
         System.out.println("Your checking account is $" + balance);
      }

      public void checkBalance() {
         printBalance();
         super.printBalance();
      }
   }
   ```
## Using a Child Class as its Parent Class
* we can use a child class object where an object of its parent class is expected

   ```
   BankAccount kaylasAccount = new CheckingAccount(600.00);
   ```
* methods are overrided as if it where a member of the child class
* the child class object cast as a parent class object _does not_ have access to the child members
* we can put instances of different classes that share a parent class together in an array or arraylist

   ```
   Monster dracula, wolfman, zombie;

   dracula = new Vampire();
   wolfman = new Wolfman();
   zombie = new Zombie;

   Monster[] monsters = {dracula, wolfman, zombie};
   ```
* We can iterate through the list, regardless of the subclass, and perform the same action on them

   ```
   for(Monster monster : monsters) {
      monster.attack();
   }
   ```
* We can also pass a child instance as an argument for a parent class in a method