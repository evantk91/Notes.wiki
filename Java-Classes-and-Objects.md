## Introduction
* allows creation of custom data type
* **class** is a specification of the new data type (defines attributes and functionality)
* **object** is an instance of the class
* programs are built around objects and their interactions
## Classes in Java
* Java has predefined classes such as System
* Example custom class:

   ```
   public Class Car {
   //scope of Car starts after curly brace
      public static void main(String[] args) {
         //scope of main() starts after curly brace

         //program tasks   
      }
      //scope of main() ends after curly brace    
   }
   ///scope of Car class ends after curly brace
   ```
* _public_ is an access level modifier that allows other classes to interact with this class
* In order to create an object, we invoke a constructor method in the within main()

   ```
   public Class Car {
      //constructor method
      public Car() {

      }

      public static void main(String[] args) {
         Car ferrari = new Car();
      }  
   }
   ```
* car is declared as a _reference data type_ whose value is a reference to the instance's memory address
* constructor sets the initial state of the object using _instance variables_ and constructor parameters

   ```
   public Class Car {
      String color;

      public Car(string carColor) {
         color = carColor;
      }

      public static void main(String[] args) {
         Car ferrari = new Car("red");
      }  
   }
   
   ```
* the type of the value at invocation must _match_ the type declared by the parameter
* we access the value of the field using the **dot operator**
* class constructors can have multiple parameters. we must pass values into the constructor at invocation in the same order as the parameters.
## Methods
* methods are repeatable, modular blocks of code used to accomplish specific tasks
* we can use methods to break down a large problem into smaller, more manageable problems

   ```
   public void checkBalance() {
      System.out.println("Hello!");
      System.out.println("Your balance is " + balance);
   }
   ```
* **void** indicates that there is no specific output from the method
* the method is available to an object of that class

   ```
   myAccount.checkBalance();
   ```
* Note: variables declared inside of method scope cannot be accessed outside of the method scope
* methods can be called with multiple parameters
* methods can be non-void and return a specified data type. The return values type must match the return type of the method.

   ```
   public int numberOfTires() {
      int tires = 4;
      return tires;
   }
   ```
* methods can be passed objects. The method can use any of the passed object's attributes

   ```
   public void energyTransfer(Droid droid) {
      int tmpBatteryLevel = batteryLevel;  
      batteryLevel = droid.batteryLevel;    
      droid.batteryLevel = tmpBatteryLevel;
   }
   ```