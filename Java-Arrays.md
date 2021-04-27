## Introduction
* An array holds a fixed number of values of one type
* Each index of an array corresponds to a different value
## Create an Array Explicitly
* We first declare the type of data it holds:

   ```
   double[] prices;
   ```
* we can then initialize the array to contain the data we want to store:

   ```
   prices = {13.15, 15.87, 14.22, 16.66};
   ```
* we can print out the contents of the array using the toString() method from the Arrays package
* the Arrays package is imported using an import statement as follows:

   ```
   import java.util.Arrays;
   ```
* elements of the array are accessed by index

   ```
   System.out.println(prices[1]);
   ```
## Create an Empty Array
* Empty arrays can be initialized with a fixed size:

   ```
   String[] menuItems = new String[5];
   ```
* An array can also be declared first then sized subsequently

   ```
   String[] menuItems;
   menuItems = new String[10];
   ```

* once the size is declared, it cannot be changed

## String[] args
* args is a parameter that is a string array
* args contains the arguments that we pass in from the terminal when we run the class file
* Example:

   ```
   public class HelloYou {
      public static void main(String[] args) {
         System.out.println("Hello " + args[0]);
      }
   }
   ```
* When we run the file in the terminal we can pass in an argument

   ```
   java HelloYou Laura
   ```
* This results in the output

   ```
   Hello Laura
   ```