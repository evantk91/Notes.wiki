## Static vs. Non-Static Method
* a **static** method
   * belongs to an entire class, not a specific object of the class 
   * can be called without creating an object of the class
   * Note: main() is a static method called on your custom class

   ```
   class Numbers {
      public static void main(String[] args) {
         int smallerNumber = Math.min(3, 10);
         System.out.println(smallerNumber);
      }
   }
   ```
* Note: static methods cannot interact with non-static instance variables
* a **non-static** method requires an object of the class is created
* the non-static method is then called on the object

   ```
   class Numbers {
      int firstNumber;
      int secondNumber;

      public Numbers(int num1, int num2) {
         firstNumber = num1;
         secondNumber = num2;
      }

      public int returnSum() {
         return firstNumber + secondNumber;
      }

      public static void main(String[] args) {
         Numbers myNumbers = new Numbers(2, 5);
         int sum = myNumbers.returnSum();
         System.out.println(sum);
      }
   }
   ```
* if an object is not created, a non-static method cannot be accessed
## Math class
* Every method in the math class is static
* several useful methods:
   * abs()
   * pow()
   * sqrt()
   * random()
* if the Math class is imported, we only need to reference the method name

   ```
   import static java.lang.Math.*;

   class Numbers {
      public static void main(String[] args) {
         int smallerNumber = min(3, 10);
         System.out.println(smallerNumber);
      }
   }
   ```
## Static variables
* static variables belong to the class itself instead of a particular object

   ```
   public class Dog {
      public static String genus = "Canis";
   }
   ```
* you can access static variables from a specific object of the class
* we can edit static variables similar to any non-static variable