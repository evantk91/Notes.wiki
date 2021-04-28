## Introduction
* Arrays in Java are limited in that once an array is created, it has a fixed size
* To create mutable and dynamic lists, we can use Java's ArrayLists
* We import the ArrayList package as well:

   ```
   import java.util.ArrayList
   ```
## Creating ArrayLists
* we declare the type of objects it will hold

   ```
   ArrayList<String> babyNames;
   ```
* ArrayLists use generics. Generics are a Java construct that allows us to define classes and objects as parameters.
* For this reason, we cannot use primitive types
* We can initialize an empty ArrayList

   ```
   babyNames = new ArrayList<String>();
   ```
 ## Adding an item to an ArrayList
* add() method is used in two ways
   * providing one argument representing the value to be inserted allows adding element to the end of the ArrayList

      ```
      carShow.add(ferrari);
      ```
   * providing the index of the new element and the new element allows adding element at a specific index

      ```
      carShow.add(1, corvette);
      ```
* We can get the size of an ArrayList as follows:

   ```
   carShow.size();
   ```
## Accessing element
* we use the get method to access an element at an index

   ```
   carShow.get(0);
   ```
* we can change the value of an element using the set method

   ```
   carShow.set(0, 'porsche');
   ```
* we can remove an item by specifying the index or value to be removed

   ```
   carShow.remove(0);
   carShow.remove('porsche');
   ```
